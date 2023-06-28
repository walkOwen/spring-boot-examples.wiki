package cotest.utils;

import com.huawei.cotest.util.ProjectFileUtil;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.io.*;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

/**
 *  按要求在指定的CSV文件中，修改所有行数据的2个时间值（每行第4列和第9列）
 *  并能针对某一行数据特殊修改时间
 *  @Date 2022/2/10
 */
public class CsvModifyContentUtil {

    static final Logger logger = LoggerFactory.getLogger(CsvModifyContentUtil.class);
    // 获取用户当前项目的绝对路径(D:\TestCase\ct_core\resources\ upload\)
    private static final String FolderName = System.getProperty("user.dir") + "\\resources\\upload\\";

    /**
     * 修改CSV文件的方法入口
     * @param environmentType 环境别：（X86 或 C3）
     * @param nextTime 需修改的第一个时间值（每行的第4列）
     * @param nextDataTime 需修改的第二个时间值（每行的第9列）
     * @param specialLine 指定需要特殊修改的行数
     * @param specialNextTime 需特殊修改的第一个时间值（每行的第4列）
     * @param specialNextDataTime 需特殊修改的第二个时间值（每行的第9列）
     */
    public static boolean modifyCsvContent(String environmentType, String nextTime, String nextDataTime, int specialLine,
                                           String specialNextTime, String specialNextDataTime) {
        // 不同环境下取的文件名称不一致，SchedulePlan_OutputX86.csv和SchedulePlan_OutputC3.csv
        String filePath = FolderName + ("X86".equals(environmentType) ? "SchedulePlan_OutputX86.csv" : "SchedulePlan_OutputC3.csv");
        logger.info("===> environmentType: " + environmentType + ", filePath: "  + filePath);

        // 1、获取CSV文件的所有内容，并完成修改时间；
        List<List<String>> lists = getAndChangeContent(filePath, nextTime, nextDataTime, specialLine,
                specialNextTime, specialNextDataTime);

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
            String s = list + "\r\n";
            FileOutputStream fos;
            try {
                fos = new FileOutputStream(file, true);
            } catch (FileNotFoundException e) {
                e.printStackTrace();
                return false;
            }
            PrintStream ps = new PrintStream(fos);
            ps.print(s);
            ps.close();
        }

        return true;
    }

    /**
     * 对获取CSV文件的List数据进行遍历，修改指定位置的数据
     * @param nextTime 需修改的第一个时间值（每行的第4列）
     * @param nextDataTime 需修改的第二个时间值（每行的第9列）
     * @param specialLine 指定需要特殊修改的行数
     * @param specialNextTime 需特殊修改的第一个时间值（每行的第4列）
     * @param specialNextDataTime 需特殊修改的第二个时间值（每行的第9列）
     */
    private static List<List<String>> getAndChangeContent(String filePath, String nextTime, String nextDataTime,
            int specialLine, String specialNextTime, String specialNextDataTime) {

        List<List<String>> newLists = new ArrayList<>();
        List<String> newList;
        List<String> tempList;
        // 获取CSV文件中每一行内容
        List<List<String>> lists = listFileContent(filePath);
        if (lists != null && lists.size() > specialLine) {

            for (int i = 0; i < lists.size(); i++) {

                newList = new ArrayList<>();
                // 一行CSV文件内容
                tempList = lists.get(i);
                logger.info("===> tempList.size: " + tempList.size() + ", tempList: "  + tempList);

                for (int j = 0; j < tempList.size(); j++) {

                    if (i == 0) {
                        // 第一行为标题行，不需要更改
                        newList.add(tempList.get(j));

                    } else if (j == 3) {
                        // 修改CSV文件中第4列 nextTime 的值
                        if (specialLine != 0 && (specialLine - 1) == i) {
                            // 如果是指定的特殊行，取特殊的时间值
                            newList.add(specialNextTime);
                        } else {
                            newList.add(nextTime);
                        }

                    } else if (j == 8) {
                        // 修改CSV文件中第9列 nextDataTime 的值
                        if (specialLine != 0 && (specialLine - 1) == i) {
                            // 如果是指定的特殊行，取特殊的时间值
                            newList.add(specialNextDataTime);
                        } else {
                            newList.add(nextDataTime);
                        }

                    } else {
                        newList.add(tempList.get(j));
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
        return lists;

    }

}