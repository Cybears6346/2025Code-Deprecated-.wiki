All 2025 code should be documented and explained in this page, file by file.  
Use the table of contents to move from page to page.  
When creating pages, please be sure to detail what every (non-commented) method does and feel free to explain why certain methods are commented if necessary.

# Contents  
1. Subroutines  
 a. AlgaeArm.java  
 b. AlgaeWheel.java  
 c. Autonomous.java  
 d. Camera.java  
 e. Controllers.txt  
 f. Driving.java  
 g. Elevator.java (and Elevator.txt)  
 h. Shooter.java  
 i. SparkConfigure.java  
2. Base folder  
 a. Main.java  
 b. Robot.java  
3. Vendor dependencies  
 a. REVlib.json  
 b. WPILibNewCommands.json  
# Subroutines
## AlgaeArm.java
Controls the robot arm used to knock off algae. Uses a Spark Flex motor with ID 9 and two limit switches (bottom and top) on channels 4 and 5 respectively.  
  
  
Initial() method - Calls the (potentially poorly named) initialize method from SparkConfigure.java  
getArmBottomLS() method - Returns the **value** (boolean) of the limit switch for the bottom of the arm.  