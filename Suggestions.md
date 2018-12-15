## Please feel free to leave comments and suggestions here.

BB: Just thinking about the "boilerplate" lifecycle example() I think we can learn a lot from what the [robotpy team did](https://github.com/robotpy/robotpy-wpilib) which they call a pure python version of wpilib. However I think a more accurate description is a pure python implementation of the "lifecycle" that sits atop the wpilib hardware abstraction library (HAL). From their docs they list the [four packages](https://github.com/robotpy/robotpy-wpilib#packages) that robotpy provides. One of which is the `wpilib` module as mentioned above, the other three are related to the HAL `hal-base` is shared code between `hal-sim` and `hal-roborio`

BB: I would love to see an implementation of the wpilib HAL that works on a Raspberry PI. What is the smallest set of hardware that we could add to a PI to have a functional robot controller?

BB: Rough concept of what robot code might look like:
```javascript
const ELEV_PWM_PORT = 1;

const ELEV_DIO_TOP = 1;
const ELEV_DIO_LOW = 2;

//really should be a singleton...
//never going to have more than one elevator subsystem
// djl -- There could be. Or the elevator could be multi-stage. 
// That said, let's make it a singleton...
class ElevatorSubsystem 
{
  #instance;

  constructor()
  {
    if (#instance)
    {
      return #instance;
    }

    this.controller = new SpeedController(ELEV_PWM_PORT);
    this.topLimit = new DigitalIO(ELEV_DIO_TOP);
    this.lowLimit = new DigitalIO(ELEV_DIO_LOW);

    this.#instance = this;
  }

  moveUp(speed=1) 
  {
    if (! this.topLimit.get()) 
    {
      this.controller.set(speed);
      this.topLimit.on('pressed', () => this.stop);
    }
  }

  stop()
  {
    this.controller.set(0);
  }
}

const elevator = new ElevatorSubsystem();
const js1 = new JoyStick(1);

js1.btn.x
  .on('keydown', () => elevator.moveUp())
  .on('keyup',   () => elevator.stop());
```