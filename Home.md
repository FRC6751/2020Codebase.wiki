# Welcome to the 2020Codebase wiki!

The code for Team 6751 is broken into the following subsections:
* Base Classes: Robot, OI(Operator Input) and Robot Map
* Sub-systems: Drivetrain, Roller, Arm and Climber
* Commands: (split into three packages) teleoperative, autonomous and preprogrammed
* Utilities: three Joystick controller configurations (only PS4Gamepad is used)

The robot is based on the [WPILIB Command Design Pattern](https://docs.wpilib.org/en/latest/docs/software/commandbased/what-is-command-based.html)

## Robot Creation
During creation of the Robot object, each sub-system is created and registers with the Scheduler. The Scheduler is responsible for telling each sub-system to perform any Commands that have been initiated through autonomous or teleoperative mechanism.

## Robot Initialization (Sub-systems, Commands, Controllers)
During initialization of the Robot object, the OI(Operator Interface) is created and registers Commands to the assigned Buttons on the controller. For the Roller, Arm and Climber, there is a single Command Class created for each.  During creation of the Command object, we simply tell it whether the Command will increase or decrease speed.

## Drivetrain
For the Drivetrain class, we define a default Command to run which links it to DriveTeleOp.  DriveTeleOp does a simple ArcadeDrive command.  **Any speed adjustments needed for the Drivetrain should happen in the Drivetrain class.**

## Autonomous
Lastly, the class AutonomousCommands handles the processing of the robot autonomous mode.  The class extends the CommandGroup class which allows us to simply add other Command objects that process in sequence.  The drive speed, drive duration and roller duration are all configured in the AutonomousCommands class.  The AutonomousCommands are executed by calling the _start()_ method within the _Robot.autonomousInit()_ method.