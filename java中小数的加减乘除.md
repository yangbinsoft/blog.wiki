昨天修改一个项目的时候，突然发现收银时出现了问题，本来是

单价 * 数量 * 折扣=应收金额 或者正常的加减，会突然出现很多个小数，

`
   public static void main(String[] args) {
        double kk = 3.14;
        kk += 0.37;
        float ff = 3.14f;
        ff += 0.37f;
        System.out.println("double kk =" + kk);
        System.out.println("float ff =" + ff);
    }


`