* One possible place to implement the remote procedure call interface is where the Java/C++ interface occurs. This would be accomplished by implementing each of the functions in `allwpilib.git/hal/src/main/native/cpp/jni/*` as remote procedure call server-side functions.
  * There do not appear to be any methods therein which generate events. Rather, they are all immediately-returning functions with values obtained from the C++ side, or are functions that manipulate values on the C++ side.
  * The advantages of implementing the RPCs at this interface are:
    * it is a fairly simple set of methods to implement, and thus could be accomplished quickly and constently, and could be easily tested
    * it still retains the Driver Station interface and all of the `field` control and safety features within the core C++ code
    * the JavaScript implementation can be designed from the ground up to be appropriate for JavaScript, rather than, if the RPCs were farther up into the Java code, a JavaScript interface to a Java-appropriate design
  * The disadvantages of implementing the RPCs here, rather than farther into the Java code are that
    * the entirety of the functionality provided in the Java code need be recreated in JavaScript.
    * the learning curve for people transitioning from Java to JavaScript, will be steeper, as the API will be entirely different
