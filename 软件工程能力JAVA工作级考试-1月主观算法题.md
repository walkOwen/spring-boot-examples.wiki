/**
 * 给定一个经过编码的字符串，返回它解码后的字符串。
 * 编码规则为：K[encoded_string],表示其中方括号内部的encoded_string正好重复K次。
 * @param args
 */
public static void main(String[] args) {
    System.out.println(decodeString("3[a]2[bc]"));
}

public static String decodeString (String s) {
    Stack<String> stack = new Stack<>();
    Stack<Integer> nums = new Stack<>();
    StringBuilder res = new StringBuilder();
    StringBuilder t = new StringBuilder();
    int num = 0;
    for (int i = 0; i < s.length(); i++) {
        char ch = s.charAt(i);
        if (ch >= '0' && ch <= '9') {
            num = num * 10 + ch - '0';
        } else if (ch == '[') {
            if (num > 0) {
                nums.push(num);
            }
            stack.push(t.toString());
            t = new StringBuilder();
            num = 0;
        } else if (ch >= 'a' && ch <= 'z') {
            t.append(ch);
        } else if (ch == ']') {
            StringBuilder sb = new StringBuilder();
            String str = stack.pop();
            sb.append(str);
            int number = nums.pop();
            for (int j = 0; j < number; j++) {
                sb.append(t);
            }
            t = sb;
        }
    }
    return t.toString();
}

/**
 * 给定一个字符串，请你找出其中不含有重复字符的“最长子串”的长度
 * @param args
 */
public static void largestSize(String[] args) {
    int largestSize = 0;
    String str = "gvhasdvbka";
    char[] charAry = str.toCharArray();
    for (int i = 0; i < charAry.length; i++) {
        String tempStr = charAry[i] + "";
        for (int j = i + 1; j < charAry.length; j++) {
            if (tempStr.contains(charAry[j] + "")) break;
            tempStr += charAry[j];
        }
        if (largestSize < tempStr.length()) largestSize = tempStr.length();
    }
    System.out.println(largestSize);
}

/**
 * 请根据每日气温列表，重新生成一个列表
 * temperatures=[73,74,75,71,69,72,76,73]
 * 输出：[1,1,4,2,1,1,0,0]
 * @param args
 */
public static void temperatures(String[] args) {
    List<Integer> list = new ArrayList<>();
    int[] temperatures = {73,74,75,71,69,72,76,73};
    for (int i = 0; i < temperatures.length; i++) {
        int dayNo = 0;
        for (int j = i + 1; j < temperatures.length; j++) {
            if (temperatures[i] < temperatures[j]) {
                dayNo = j - i;
                break;
            }
        }
        list.add(dayNo);
    }
    System.out.println(list.toString());
}