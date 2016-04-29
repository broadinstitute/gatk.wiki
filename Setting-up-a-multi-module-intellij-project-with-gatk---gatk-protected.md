To set up a multi module project in intellij with gatk and other modules depending on it, do the following:

+ File -> New Project
+ Choose Empty Project and OK
+ Choose a new project name, ex: "gatk-combined" and OK
+ A new project will open into the Project Structure page.
  + choose the Modules tag -> hit the + icon in the middle pane -> choose Import Module
  + select your gatk directory and OK
  + choose Import module from external model and select gradle, hit Next
  + choose Default gradle wrapper, hit Finish
+ Repeat the module import process for Gatk-Protected
+ Apply the changes and closet he Project Structure window
+ Wait for everthing to index, you'll know it's all ready when you can run a unit test in gatk-protected
+ Reopen the Project Structure window and navigate to modules
  +  The module structure should look slightly different now that it's built things
+ Select the new gatk-protected-main module, press the + button and add a Module dependency
  + add a dependency on gatk-main
+ Repeat for gatk-protected-test
+ Apply changes
+ Test by attempting a move refactor from gatk-protected to gatk.  If everything is wired up correctly it shouldn't complain. 