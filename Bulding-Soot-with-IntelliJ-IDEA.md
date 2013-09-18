Building Soot with IntelliJ IDEA**   (Contributed by Konrad Jamrozik ([GitHub](https://github.com/KJamrozik)))

Step1: Download IntelliJ IDEA from [Jetbrains](http://www.jetbrains.com/idea/download/)

Step2: Go to import project and select your '.project' file and click OK.

Step3: Check the box with ‘keep project and module file in’ and ‘project format as ‘.idea'.
Note: Because we are keeping the project files in '.idea' dir, all of them will be ignored with ".idea" line in .gitignore

![Fig 10](http://3.bp.blogspot.com/-H8lF-N3FVnk/UiczHRGe8oI/AAAAAAAAAUM/lYHUJBcSiD4/s1600/aa.bmp)

Step4: Uncheck all projects except Soot. The unchecked projects are related to eclipse plug-in.             
Note: Build path will be broken. Java SDK probably won't be recognized and some jars          
      might be missing.

Step5: Change the module's dependencies storage format to IntelliJ IDEA, so you won't modify the .classpath file.You can easily fix the SDK by resetting it. So for this

Step6: Go to view and open module settings and Dependencies tab and select your Java version.

![Fig 11](http://2.bp.blogspot.com/-PHGO5sCZwAw/UiczNTaLeCI/AAAAAAAAAUU/qGoGnX0Ldoo/s1600/ADDDASDAD.jpg)
                     
Step7: Download the missing jars: 
       heros.jar and jasminclasses.jar,  which are available from                  
       http://vandyk.st.informatik.tu-darmstadt.de/abc/           
       ant.jar is available e.g. at 
       http://mvnrepository.com/artifact/org.apache.ant/ant/1.9.2  
       java_cup.jar can be found in Sable/jasmin repo at
       https://github.com/Sable/jasmin/tree/master/libs

Now Put these files in ./libs_intellij so they are picked up by .gitignore. The final dependencies should resemble (java_cup.jar is not on the screenshot, but it should be)
 
![Fig 12]( http://4.bp.blogspot.com/-TMP61InWt5Y/UiczdtJkDFI/AAAAAAAAAUc/OEzmpZx5swM/s1600/12.png )     
      
Step8: Now create Run configuration by going to Run -> edit configuration

![Fig 13](http://3.bp.blogspot.com/-Hp-1KtAUEho/Uiczg-4umyI/AAAAAAAAAUk/Rp6Alh50Aok/s1600/123.png )           

Congratulations! You have successfully imported & built soot with IntelliJ IDEA.