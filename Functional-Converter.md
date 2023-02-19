```
public static void main(String[] args) {
       new TestDemo().test(Arrays.asList(1, 2, 3));
   }
public void test(List<Integer> ls) {
        for (Integer l : ls)
           System.out.println(l);
   }
```