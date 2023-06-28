package cotest.utils;

import com.huawei.cotest.util.ProjectFileUtil;
import groovy.transform.Synchronized;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.io.*;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;
import java.util.Map;
import java.util.concurrent.locks.ReadWriteLock;
import java.util.concurrent.locks.ReentrantReadWriteLock;
import java.util.stream.Collectors;

/**
 *  按要求在指定的CSV文件中，修改所有行数据的2个时间值（每行第4列和第9列）
 *  并能针对某一行 或 多行数据进行特殊修改时间
 *  @Date 2022/2/10
 */
public class CsvModifyContentUtil {

    static final Logger logger = LoggerFactory.getLogger(CsvModifyContentUtil.class);
    // 读写锁
    private static ReadWriteLock readWriteLock = new ReentrantReadWriteLock();

    // 获取用户当前项目的绝对路径(D:\TestCase\ct_core\bin\)
    private static final String resourceFilePath = CommUtil.getResourcePath("");
    // 获取用户当前项目的绝对路径(D:\TestCase\ct_core\resources\ upload\)
    private static final String FolderName = resourceFilePath.substring(0, resourceFilePath.indexOf("bin\\"))
            + "resources\\upload\\";

    /**
     * 修改CSV文件的方法入口
     * @param environmentType 环境别：（X86 或 C3）
     * @param nextTime 需修改的第一个时间值（每行的第4列）
     * @param nextDataTime 需修改的第二个时间值（每行的第9列）
     * @param mapList 指定特殊修改时间行数的集合
     */
    public static boolean modifyCsvContent(String environmentType, String nextTime, String nextDataTime,
                                           List<Map<String, Object>> mapList) {

        // 写锁
        readWriteLock.writeLock().lock();

        logger.info("===> FolderName: " + FolderName);

        // 不同环境下取的文件名称不一致，SchedulePlan_OutputX86.csv和SchedulePlan_OutputC3.csv
        String filePath = FolderName + ("X86".equals(environmentType) ? "SchedulePlan_OutputX86.csv" : "SchedulePlan_OutputC3.csv");
        logger.info("===> environmentType: " + environmentType + ", filePath: "  + filePath);

        // 1、获取CSV文件的所有内容，并完成修改时间；
        List<List<String>> lists = getAndChangeContent(filePath, nextTime, nextDataTime, mapList);

        // 2、删除旧CSV文件，创建一个新的CSV文件
        File file;
        try {
            file = new File(filePath);
            file.delete();
            file.createNewFile();
        } catch (IOException e) {
            e.printStackTrace();
            return false;
        }

        // 3、将改变后的内容写入新的CSV文件中
        for (List<String> list : lists) {
            String str = String.join(",", list) + "\r\n";
//            System.out.println("===---=== str: " + str);
            FileOutputStream fos;
            try {
                fos = new FileOutputStream(file, true);
            } catch (FileNotFoundException e) {
                e.printStackTrace();
                return false;
            }
            PrintStream ps = new PrintStream(fos);
            ps.print(str);
            ps.close();
        }

        // 关闭写锁；
        readWriteLock.writeLock().unlock();

        return true;
    }

    /**
     * 对获取CSV文件的List数据进行遍历，修改指定位置的数据
     * @param filePath 指定的文件位置及文件名
     * @param nextTime 需修改的第一个时间值（每行的第4列）
     * @param nextDataTime 需修改的第二个时间值（每行的第9列）
     * @param mapList 指定特殊修改时间行数的集合
     */
    private static List<List<String>> getAndChangeContent(String filePath, String nextTime, String nextDataTime,
                                                          List<Map<String, Object>> mapList) {

        List<List<String>> newLists = new ArrayList<>();
        List<String> newList;
        List<String> tempList;
        // 获取CSV文件中每一行内容
        List<List<String>> lists = listFileContent(filePath);

        // 特殊修改的行数的集合
        List<Object> lineNoList = new ArrayList<>();
        if (mapList != null && mapList.size() > 0) {
            lineNoList = mapList.stream().map(e -> e.get("lineNo")).collect(Collectors.toList());
        }

        if (lists != null && lists.size() > 0) {

            for (int i = 0; i < lists.size(); i++) {

                newList = new ArrayList<>();
                // 一行CSV文件内容
                tempList = lists.get(i);
                logger.info("===> tempList.size: " + tempList.size() + ", tempList: "  + tempList);
                for (int j = 0; j < tempList.size(); j++) {
                    /**
                     * 第一行：标题不改
                     * 含有指定行数的行：从list集合中读取特殊时间值
                     * 其它行：修改默认的时间值
                     */
                    if (i == 0) {
                        // 第一行为标题行，不需要更改
                        newList.add(tempList.get(j));

                    } else if (lineNoList.contains(i + 1)) {
                        // 特殊修改的行数
                        int lineNo = i + 1;
                        List<Map<String, Object>> spclist = mapList.stream().filter(e ->
                                (int)e.get("lineNo") == lineNo).collect(Collectors.toList());
                        if (j == 3) {
                            newList.add(String.valueOf(spclist.get(0).get("nextTime")));
                        } else if (j == 8) {
                            newList.add(String.valueOf(spclist.get(0).get("nextDataTime")));
                        } else {
                            newList.add(tempList.get(j));
                        }

                    } else {
                        // 其他行，默认修改时间
                        if (j == 3) {
                            newList.add(nextTime);
                        } else if (j == 8) {
                            newList.add(nextDataTime);
                        } else {
                            newList.add(tempList.get(j));
                        }

                    }
                }

                logger.info("===> newList: " + newList);
                newLists.add(newList);

            }
            logger.info("===> newLists: " + newLists);
        }

        return newLists;
    }

    /**
     * 解析CSV文件，将文件的内容添加到List集合中
     * List中嵌套List遍历出所有内容
     * @return List<List<String>>
     */
    private static List<List<String>> listFileContent(String filePath) {

        // 读锁
        readWriteLock.readLock().lock();

        List<List<String>> lists = new ArrayList<>();
        BufferedReader br = null;
        try {
            br = new BufferedReader(new FileReader(filePath));
            String lineData;
            while ((lineData = br.readLine()) != null) {
                String[] splitRes = lineData.split(",");
                List tempList = new ArrayList<>(Arrays.asList(splitRes));
                lists.add(tempList);
            }
        } catch (IOException e) {
            e.printStackTrace();
            logger.error("getRowNum error");
        } finally {
            if (br != null) {
                try {
                    br.close();
                } catch (IOException e) {
                    e.printStackTrace();
                    logger.error("br close error");
                }
            }
        }
        logger.info("===> File的行数: " + lists.size() + "， list: " + lists);

        // 关闭读锁；
        readWriteLock.readLock().unlock();

        return lists;

    }

}