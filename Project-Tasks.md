* Design project architecture 
    * Draw class diagram

* Implement individual robotic nodes
    * Create robot superclass with a generic publisher
    * Design robot casts with specific publisher (Template method?)
    		* Design Harvesting robots
        		* Picker
        		* Carrier
    		* Design Animals
        		* Decide on animal to model
    		* Design People
        		* Worker
        		* Visitor

* Message passing among robots
    	* Implement stage subscriber
    	* Implement subscriber/publisher commands in each robot
    	* Setup roscore, run publisher & subscriber

* Simulating the environment where the robots operate
    	* Create worldfile to be used
    	* Implement code to automatically generate worldfile from xml (optional)

* Implementing the robot interactions with each other and the environment
    	* Implement interaction logic in each robot
        	* Interaction with the world
			* Define & implement interactions with world
        	* Interaction with other robots
			* Define & implement interactions with other robots

* Creating test cases to demonstrate the features of your simulator
    	* Determine test cases
    	* Implement test cases