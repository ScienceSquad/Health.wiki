1. In the GitHub Desktop app, clone the repository.
[[images/step1.png]]

2. Once cloned, you should see something like this.
[[images/step2.png]]

3. Now open up Android Studio or IntelliJ IDEA (either works).
[[images/step3.png]]

4. Select **Import Project** and navigate to the location you cloned the project to.
[[images/step4.png]]

5. Select **Create project from existing sources**.
[[images/step5.png]]

6. The following dialogs should be pre-filled, so just click next.
[[images/step6.png]]

7. If you see a message like this (overwriting a file), just click **Yes**.
[[images/step7.png]]

8. Click next. 
[[images/step8.png]]

9. Click next. 
[[images/step9.png]]

10. Click next. 
[[images/step10.png]]

11. Click next. 
[[images/step11.png]]

12. Click finish. 
[[images/step12.png]]

13. You should now see an empty project workspace. Select **Import Gradle project**.
[[images/step13.png]]

14. Make sure you select **Use auto-import** and click next.
[[images/step14.png]]

15. You'll now see two modules for any Android project. Click **OK**.
[[images/step15.png]]

16. Go to **File > Project Structure**.
[[images/step16.png]]

17. Select the latest Android **Project SDK** (in this case, **API 23**). Also, ensure the **Project Language Level** is set to **8**.
[[images/step17.png]]

18. Head to **Modules** and delete the module marked **main** -- this isn't compilable.
[[images/step18.png]]

19. For the other two modules, make sure the **Language Level** is set to **8** again.
[[images/step19.png]]

20. Open up any Java source file and **Run Project**, and you should see a setup like this.
[[images/step20.png]]

All done! :smile: 