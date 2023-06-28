package cotest.utils;

import com.alibaba.fastjson.JSONObject;
import com.google.gson.JsonObject;
import com.google.gson.JsonParser;
import org.apache.commons.lang3.StringUtils;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.io.*;
import java.util.ArrayList;
import java.util.List;
import java.util.Map;
import java.util.concurrent.locks.ReadWriteLock;
import java.util.concurrent.locks.ReentrantReadWriteLock;

/**
 *  比较数据的工具类
 *  先将获取的数据集存放到指定的json文件中
 *  （如：D:\Code\TestCase_Clone_20200110\TestCase\ct_core\bin\performance\temporarySaveJsonData.json）
 *  再通过校验对比是否一致
 *  @Date 2022/1/11
 */
public class CompareJsonDataUtil {

    static final Logger logger = LoggerFactory.getLogger(CompareJsonDataUtil.class);
    // 获取用户当前项目的绝对路径(D:\Code\TestCase_Clone_20200110\TestCase\ct_core\bin\)
    private static final String resourceFilePath = CommUtil.getResourcePath("");
    // 拼接存放文件的位置(D:\Code\TestCase_Clone_20200110\TestCase\ct_core\bin\performance\)
    private static final String filePath = resourceFilePath + "performance" + File.separator;

    // 读写锁
    private static ReadWriteLock readWriteLock = new ReentrantReadWriteLock();

    /**
     * 将数据存放到指定的位置，生成Json文件（未指定文件名，自己上传文件名称）
     * @param fileName
     * @param listContainer
     * @return boolean 文件创建返回成功与否
     */
    public static boolean createJsonFileByFileName(String fileName, List<JsonObject> listContainer) {
        logger.info("listContainer: " + listContainer.toString());
        // 标记文件生成是否成功
        boolean flag = true;

        String fileFullPath = filePath + fileName + ".json";
        logger.info("fileFullPath: " + fileFullPath);

        // 写锁
        readWriteLock.writeLock().lock();

        // 生成json格式文件
        try {
            // 保证创建一个新文件
            File file = new File(fileFullPath);
            if (!file.getParentFile().exists()) { // 如果父目录不存在，创建父目录
                file.getParentFile().mkdirs();
            }
            if (file.exists()) { // 如果已存在,删除旧文件
                file.delete();
            }
            file.createNewFile();

            // 将格式化后的字符串写入文件
            Writer write = new OutputStreamWriter(new FileOutputStream(file), "UTF-8");
            write.write(listContainer != null && listContainer.size() > 0 ? listContainer.toString() : "");
            write.flush();
            write.close();

        } catch (Exception e) {
            flag = false;
            e.printStackTrace();
        } finally {
            // 关闭写锁；
            readWriteLock.writeLock().unlock();
        }
        logger.info("flag: " + flag);
        // 返回是否成功的标记
        return flag;
    }

    /**
     * 向指定的Json文件中添加内容，不覆盖Json文件
     * @param fileName
     * @param listContainer
     * @return
     */
    public static boolean appendContentToJsonFile(String fileName, List<JsonObject> listContainer) {
        logger.info("fileName: " + fileName + ", listContainer: " + listContainer);
        // 标记文件生成是否成功
        boolean flag = true;

        String fileFullPath = filePath + fileName + ".json";
        logger.info("fileFullPath: " + fileFullPath);

        // 写锁
        readWriteLock.writeLock().lock();

        try {
            File f = new File(fileFullPath);
            if (!f.exists()) {
                f.createNewFile();
            }
            BufferedWriter output = new BufferedWriter(new FileWriter(f, true));
            output.write(listContainer != null && listContainer.size() > 0 ? listContainer.toString() : "");
            output.close();
        } catch (IOException e) {
            flag = false;
            e.printStackTrace();
        } finally {
            // 关闭写锁；
            readWriteLock.writeLock().unlock();
        }
        logger.info("flag: " + flag);
        return flag;
    }

    /**
     * 查询指定地址的json文件，获取相关参数
     * @param dataId 传入的数据ID
     * @param fileName 指定的文件名称
     * @return List<Object>
     */
    public static JSONObject getObjFromJsonFileByIdAndFileName(String dataId, String fileName){
        logger.info("dataId: " + dataId + ", fileName: " + fileName);
        JSONObject returnObj = null;
        // Json文件的绝对路径
        String fileFullPath = filePath + fileName + ".json";
        logger.info("fileFullPath: " + fileFullPath);

        // 读锁
        readWriteLock.readLock().lock();

        try {
            // 获取json文件所有内容
            String jsonData = FileUtil.readFile(fileFullPath);
            logger.info("jsonData: " + jsonData);
            // 将Json数据转换为list，并循环遍历
            List<Object> listContainer = JSONObject.parseArray(jsonData);
            logger.info("listContainer: " + listContainer);
            for (Object obj: listContainer) {
                logger.info("obj: " + obj);
                // 校验保存的数据，匹配对应的ID；
                if (obj!= null && obj.toString().contains(dataId)) {
                    returnObj = (JSONObject) JSONObject.toJSON(obj);
                    logger.info("returnObj: " + returnObj + ", createId:" + returnObj.get("createId"));
                    break;
                }
            }
        } catch (Exception e) {
            e.printStackTrace();
        } finally {
            // 关闭读锁；
            readWriteLock.readLock().unlock();
        }
        logger.info("returnObj: " + returnObj);
        return returnObj;

    }



    /**
     * 查询指定地址的json文件，校验 ID 是否一致
     * @param dataId
     * @return
     */
    public static boolean checkJsonFileByIdAndFileName(String dataId, String fileName) {
        logger.info("dataId: " + dataId);
        // 标记文件生成是否成功
        boolean flag = true;

        String fileFullPath = filePath + fileName + ".json";
        logger.info("fileFullPath: " + fileFullPath);

        // 读锁
        readWriteLock.readLock().lock();

        String jsonData = "";
        try {
            jsonData = FileUtil.readFile(fileFullPath);
            // 校验Json数据的 ID 是否一致
            flag = StringUtils.isNotEmpty(jsonData) && jsonData.contains(dataId) ? true : false;
        } catch (Exception e) {
            flag = false;
            e.printStackTrace();
        } finally {
            // 关闭读锁；
            readWriteLock.readLock().unlock();
        }
        logger.info("jsonData: " + jsonData + ", flag: " + flag);
        return flag;

    }

    /**
     * 将获取的数据集存放到指定的json文件中，同时把ID也存放到json中(指定的固定位置)
     * @param listContainer
     * @return
     */
    public static boolean createJsonFile(List<List<Object>> listContainer) {
        logger.info("listContainer: " + listContainer.toString());
        // 标记文件生成是否成功
        boolean flag = true;

        String fileFullPath = filePath + "temporarySaveJsonData.json";
        logger.info("fileFullPath: " + fileFullPath);

        // 写锁
        readWriteLock.writeLock().lock();

        // 生成json格式文件
        try {
            // 保证创建一个新文件
            File file = new File(fileFullPath);
            if (!file.getParentFile().exists()) { // 如果父目录不存在，创建父目录
                file.getParentFile().mkdirs();
            }
            // 如果已存在,删除旧文件
            if (file.exists()) {
                file.delete();
            }
            file.createNewFile();

            // 将格式化后的字符串写入文件
            Writer write = new OutputStreamWriter(new FileOutputStream(file), "UTF-8");
            write.write(listContainer != null && listContainer.size() > 0 ? listContainer.toString() : "");
            write.flush();
            write.close();

        } catch (Exception e) {
            flag = false;
            e.printStackTrace();
        } finally {
            // 关闭写锁；
            readWriteLock.writeLock().unlock();
        }
        logger.info("flag: " + flag);
        // 返回是否成功的标记
        return flag;
    }

    /**
     * 查询指定地址的json文件，校验 ID 是否一致
     * @param dataId
     * @return
     */
    public static boolean checkJsonFileById(String dataId) {
        logger.info("dataId: " + dataId);
        // 标记文件生成是否成功
        boolean flag = true;

        String fileFullPath = filePath + "temporarySaveJsonData.json";
        logger.info("fileFullPath: " + fileFullPath);

        // 读锁
        readWriteLock.readLock().lock();

        String jsonData = "";
        try {
            jsonData = FileUtil.readFile(fileFullPath);
            // 校验Json数据的 ID 是否一致
            flag = StringUtils.isNotEmpty(jsonData) && jsonData.contains(dataId) ? true : false;
        } catch (Exception e) {
            flag = false;
            e.printStackTrace();
        } finally {
            // 关闭读锁；
            readWriteLock.readLock().unlock();
        }
        logger.info("jsonData: " + jsonData + ", flag: " + flag);
        return flag;
    }

}