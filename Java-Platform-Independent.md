>__A program works on any platform without making any changes to the code and it is possible because of Java Virtual Machine(JVM)__  

*To get the java version, go to cmd and type in java -version, press enter*  
*Java SDK file will have both Java compiler & JVM(Java Virtual Machine) for a Java class to run*  
*Byte code i.e., a .class file and JVM together make Java a portable language. Java is platform-independent whereas as the JVM is platform-dependent. Since the JVM translates the byte code into machine language and machine language depends on the Operating System being used, hence JVM is platform(OS) dependent.*  

### A short explanation of compiling process in Java:  
*1. The main program is written and saved as say __hello.java__*  
*2. After __compiling__, __hello.class__ file is generated which is in byte code.(Note:there is no linking process in Java unlike in C language which has compilation and linking)*  
*3. During execution __hello.class__ file is loaded to the __RAM__ with __Class Loader__ of __JVM__*  
*4. __Byte Code Verifier__ of __JVM__ verifies any security breaches*  
*5. __Execution Engine__ of __JVM__ translates the __byte code__ to __native machine code__*