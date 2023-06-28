获取路径问题
String userdir = System.getProperty("user.dir");

basePath = ProjectFileUtil.class.getResource("/").getPath();

path = basePath + File.separator + "bin" + File.separator + file;

// 获取用户当前项目的绝对路径(D:\TestCase\ct_core\bin\)
private static final String resourceFilePath = CommUtil.getResourcePath("");
// 获取用户当前项目的绝对路径(D:\TestCase\ct_core\resources\ upload\)
private static final String FolderName = resourceFilePath.substring(0, resourceFilePath.indexOf("bin\\"))
        + "resources\\upload\\";


// 获取用户当前项目的绝对路径(D:\Code\TestCase_Clone_20200110\TestCase\ct_core\bin\)
private static final String resourceFilePath = CommUtil.getResourcePath("");
// 拼接存放文件的位置(D:\Code\TestCase_Clone_20200110\TestCase\ct_core\bin\performance\)
private static final String filePath = resourceFilePath + "performance" + File.separator;


String jsonPath = ProjectFileUtil.getResourcePath("json/saving/qyr_test.json")//D:\Code\new\MicroLoanPortalTestCase\target\classes\json/saving/qyr_test.json
String jsonPath2 = CommUtil.getResourcePath("json/saving/qyr_test.json")///D:/Code/new/MicroLoanPortalTestCase/target/classes/\json/saving/qyr_test.json
！！！！！！！！！！！！！！！！！！！！！！！！！


Calendar cal = Calendar.getInstance();//使用默认时区和语言环境获得一个日历。
cal.add(Calendar.DAY_OF_MONTH, -1);//取当前日期的前一天.
System.out.println(cal.getTime());

SimpleDateFormat sdf = new SimpleDateFormat("yyyyMMddhhmm");
System.out.println(sdf);

String today = sdf.format(cal.getTime());
System.out.println(today);

System.out.println(today.substring(0, 8) + "0000");

try {
    Date date = sdf.parse(today.substring(0, 8)+ "0000");
    System.out.println(date);
} catch (ParseException e) {
    e.printStackTrace();
}


DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");
String createDate = LocalDateTime.now().format(formatter);
String advanceDate = LocalDateTime.now().format(formatter);
String dueDate = LocalDateTime.now().plusDays(30).format(formatter);





/**
 * SimpleDateFormat
 */
SimpleDateFormat sdf = new SimpleDateFormat("yyyyMMddhhmm");
System.out.println("sdf: " + sdf);

/**
 * Calendar
 */
Calendar calendar = Calendar.getInstance();//使用默认时区和语言环境获得一个日历。
System.out.println("calendar: " + calendar);

calendar.add(Calendar.DAY_OF_MONTH, -1);//取当前日期的前一天.
System.out.println("cal time: " + calendar.getTime());

String today = sdf.format(calendar.getTime());
System.out.println("today: " + today);
System.out.println("today Str: " + today.substring(0, 8) + "0000");

/**
 * Date(是非线程安全的，所有的日期类都是可变的)
 */
Date date = null;
try {
    date = sdf.parse(today.substring(0, 8)+ "0000");
} catch (ParseException parseException) {
    parseException.printStackTrace();
}
System.out.println("date: " + date);

String now = sdf.format(new Date());
System.out.println("now: " + now);


/**
 * LocalDateTime(java8,获取当前的日期时间)
 */
//
LocalDateTime currentTime = LocalDateTime.now();
System.out.println("当前时间: " + currentTime);

LocalDate date1 = currentTime.toLocalDate();
System.out.println("date1: " + date1);

int year = currentTime.getYear();
System.out.println("年: " +year);
Month month = currentTime.getMonth();
System.out.println("月: " + month);
int day = currentTime.getDayOfMonth();
System.out.println("日: " + day);
int hour = currentTime.getHour();
System.out.println("时: " + hour);
int minute = currentTime.getMinute();
System.out.println("分: " + minute);
int seconds = currentTime.getSecond();
System.out.println("秒: " + seconds);

LocalDateTime date2 = currentTime.withDayOfMonth(10).withYear(2012);
System.out.println("date2: " + date2);

// 12 december 2014
LocalDate date3 = LocalDate.of(2014, Month.DECEMBER, 12);
System.out.println("date3: " + date3);

// 22 小时 15 分钟
LocalTime date4 = LocalTime.of(22, 15);
System.out.println("date4: " + date4);

// 解析字符串
LocalTime date5 = LocalTime.parse("20:15:30");
System.out.println("date5: " + date5);

LocalDateTime fromDateTime = LocalDateTime.parse("2018-09-12T11:30:24");
System.out.println("fromDateTime: " + fromDateTime);
LocalDateTime toDateTime = LocalDateTime.parse("2022-02-24T11:30:24");
System.out.println("toDateTime: " + toDateTime);

/**
 * DateTimeFormatter
 */
DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");
System.out.println("formatter: " + formatter);
String createDate = LocalDateTime.now().format(formatter);
System.out.println("createDate: " + createDate);
String advanceDate = LocalDateTime.now().format(formatter);
System.out.println("advanceDate: " + advanceDate);

String dueDate = LocalDateTime.now().plusDays(30).format(formatter);
System.out.println("dueDate: " + dueDate);

String nowStr = formatter.format(LocalDateTime.now());
System.out.println("nowStr: " + nowStr);

Date begin = sdf.parse("2018-09-12 11:30:24");
System.out.println("begin: " + begin);
Date end = sdf.parse("2022-02-24 11:30:24");
System.out.println("end: " + end);

long between=(end.getTime()-begin.getTime())/1000;//除以1000是为了转换成秒
long day1=between/(24*3600);
long hour1=between%(24*3600)/3600;
long minute1=between%3600/60;
long second1=between%60/60;
System.out.println("between：" + between + ", " + day1 + "天, " + hour1 + "小时, " + minute1 + "分, " + second1 + "秒");

/**
 * java 比较时间大小
 */
String s1="2008-01-25 09:12:09";
String s2="2008-01-29 09:12:11";
DateFormat df = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");
Calendar c1 = Calendar.getInstance();
c1.setTime(df.parse(s1));
Calendar c2 = Calendar.getInstance();
c2.setTime(df.parse(s2));
int result = c1.compareTo(c2);
if (result == 0) {
    System.out.println("c1相等c2");
} else if (result < 0) {
    System.out.println("c1小于c2");
} else {
    System.out.println("c1大于c2");
}

/**
 * 计算时间差
 * 2018-09-12T11:30:24
 * 2022-02-24T11:30:2
 */
Calendar cal = Calendar.getInstance();
cal.set(Calendar.YEAR, 2018);
cal.set(Calendar.MONTH, 8);
cal.set(Calendar.DAY_OF_MONTH, 16);
cal.add(Calendar.DATE, -4);
Date startday = cal.getTime();
System.out.println("startday：" + sdf.format(startday));

Calendar cal2 = Calendar.getInstance();
cal2.set(Calendar.YEAR, 2022);
cal2.set(Calendar.MONTH, 1);
cal2.set(Calendar.DAY_OF_MONTH, 23);
cal2.roll(Calendar.DATE, 1);
Date endday = cal2.getTime();
System.out.println("endday：" + sdf.format(endday));

// 分别得到两个时间的毫秒数
long start = startday.getTime();
System.out.println("start：" + start);
long off = endday.getTime();
System.out.println("off：" + off);
//根据毫秒数计算间隔天数
long diff = off - start;
System.out.println("diff：" + diff);
long second = diff/1000;
System.out.println("second：" + second);
long minutes =diff/(1000*60);
System.out.println("minutes：" + minutes);
long hours =diff/(1000*60*60);
System.out.println("hours：" + hours);
long days = diff/(1000*60*60*24);
System.out.println("days：" + days);

double months = days/30;
System.out.println("months：" + months);
double years = days/365;
System.out.println("years：" + years);
// 有问题
double months2 = days/(1000*60*60*24*30);
System.out.println("months2：" + months2);
double years2 = between/(1000*60*60*24*365);
System.out.println("years2：" + years2);
！！！！！！！！！！！！！！！！！！！！！！！！

Java8Stream流式编程问题
List<Map<String, Object>> list = new ArrayList();
Map<String, Object> map = new HashMap<>();
map.put("lineNo", 52);
map.put("nextTime", "111");
map.put("nextDataTime", "222");
System.out.println("-------------> map: " + map);
list.add(map);
map = new HashMap<>();
map.put("lineNo", 53);
map.put("nextTime", "333");
map.put("nextDataTime", "444");
System.out.println("-------------> map: " + map);
list.add(map);
System.out.println("-------------> list: " + list);
List<Object> lineNoList = list.stream().map(e -> e.get("lineNo")).collect(Collectors.toList());

List<Map<String, Object>> spclist = list.stream().filter(e -> (int)e.get("lineNo") == 52).collect(Collectors.toList());
String.valueOf(spclist.get(0).get("nextTime"));
String.valueOf(spclist.get(0).get("nextDataTime"));

！！！！！！！！！！！！！！！！！！！！！！！
1、Java 正则表达式 Pattern.matches();
2、线程不安全的List转换为线程安全
    List<Map> resultList = Collections.synchronizedList(new ArrayList<>());
3、


