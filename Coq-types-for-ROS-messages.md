# Generate Coq types for ROS messages

The topics and messages we used so far, e.g. in specification and proofs, need not be exactly the ones used by the Robot Operating System (ROS). This enables one to not worry about ROS specific details of encoding when reasoning about a cyber-physical system. However, to run these programs via the ROS, these high level topics and messages need to be mapped to formats that ROS understands, as explained in the [next chapter](http://www.cs.cornell.edu/~aa755/ROSCoq/coqdocnew/ICreateMoveToLoc.haskellExtraction.html#lab2).

Note that agents (nodes) for ROS can be written in a variety of languages such as [C++](http://wiki.ros.org/roscpp), [Python](http://wiki.ros.org/rospy), [Java](http://wiki.ros.org/rosjava), [Haskell](https://github.com/acowley/roshask).
For example, the ROSCoq program (software agent) in our example needs to send messages to the device drivers of the robot, which are not written in Coq. 
To enable this cross language interoperation ROS defines a language independent protocol (publish/subscribe) and a [format](http://wiki.ros.org/Messages) for the messages that ROS agents (nodes) exchange, and how such messages need to be (de-)serialized.
ROS messages types are specified as language-independent [.msg files](http://wiki.ros.org/msg). 
Client libraries for a language are responsible converting a .msg file to language specific code, to create, (de-)serialize such messages in accordance with ROS guidelines, so that the agents (possibly written in a different) receiving them can correctly interpret such messages.

The [roshask] Haskell client library for ROS already provides a mechanism to generate Haskell types and utilities for ROS .msg files. Our fork of [roshask] also generates Coq wrappers for such Haskell types.
Here is an example:
ROS .msg file : http://docs.ros.org/api/geometry_msgs/html/msg/Vector3.html
Haskell type : https://github.com/aa755/ROSCoq/blob/master/doc/Vector3.hs
Coq type: http://www.cs.cornell.edu/~aa755/ROSCoq/coqdocnew/Ros.geometry_msgs.Vector3.html

 