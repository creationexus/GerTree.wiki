Given:

z.add("==");
z.add("1");
z.add("2");
x.add("?::");
x.add(z);
x.add("11");
x.add("22");
y.add("+");
y.add(x);
y.add("33");
		
System.out.println("RESULTADO="+func1(z, 0));
		
System.out.println("RESULTADO="+func1(x, 0));
		
System.out.println("RESULTADO="+func1(y, 0));

Result:

RESULTADO=false
2====== [==, 1, 2]
RESULTADO=22
3====== [==, 1, 2]
RESULTADO=55