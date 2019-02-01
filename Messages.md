Through Ros-Sharp (https://github.com/siemens/ros-sharp) which ha been compiled in the project, most of the default ROS  [message types](http://wiki.ros.org/msg) supported. 

If you want to implement a standard message that is not included within this library or want to create your own message type, you can do so by implementing the Message interface:

        internal class PoseArray: Message {
        public const string RosMessageName = "my_msgs/NewMessageType"
        public Header header;
    
        /*
        Your properties/vars
        */

        public NewMessageType(){
        }
    }

Here is an example for making a message in the `geometry_msgs` namespace:

    using System.Collections.Generic;

    namespace RosSharp.RosBridgeClient.Messages.Geometry
    {
        internal class PoseArray: Message
        {
            public const string RosMessageName = "geometry_msgs/PoseArray";
            public Standard.Header header;
            public List<Pose> poses;

            public int Count
            {
                get
                {
                    return poses.Count;
                }
            }

            public PoseArray()
            {
                header = new Standard.Header();
                poses = new List<Pose>();
            }
        }
    }


For our particular implementation, we defined a new message type `SyntheticPeds` with the following properties:
* Header
* poses
* velocities
* goal_positions
* radii 
* pref_speeds
* ids
* policies
* agentTypes

To accept this kind of data, we created a `Pedestrian` object, which also contains the Pedestrian `GameObject`.