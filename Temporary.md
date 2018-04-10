＃ 记录一些遇到但是没有时间整理的知识
## 多目运算规则 
  判断规则由左到右，对应参数由右到左
  Log.e("lyd", true ? true ? true ? "0" : "1" : "2":"3");
  Log.e("lyd", true ? true ? false ? "0" : "1" : "2":"3");
  Log.e("lyd", true ? false ? true ? "0" : "1" : "2":"3");
  Log.e("lyd", false ? true ? true ? "0" : "1" : "2":"3");
  分别输出0，1，2，3


 Attempt to invoke virtual method 'boolean java.lang.String.equals(java.lang.Object)' on a null object reference
可能是由xml文件中的<View>写成了<view>
