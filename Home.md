# **DEEP LEARNING** 

## **IN CLASS PROGRAMMING - 7** 

### **NAME : SINDHUJA THOUTULA**

### **CLASS ID : "48"**

### **TASK :**

**1. Program a new simple version game for CartPole without considering DQN**

**CODE SCREENSHOTS :**

![](https://github.com/SindhujaThoutula/Deep-Learning-ICE-7/blob/master/Document/1.1.PNG)

![](https://github.com/SindhujaThoutula/Deep-Learning-ICE-7/blob/master/Document/1.2.PNG)

![](https://github.com/SindhujaThoutula/Deep-Learning-ICE-7/blob/master/Document/1.3.PNG)

**OUTPUT SCREENSHOTS :**

![](https://github.com/SindhujaThoutula/Deep-Learning-ICE-7/blob/master/Document/1.1%20OUTPUT.PNG)

![](https://github.com/SindhujaThoutula/Deep-Learning-ICE-7/blob/master/Document/1.2%20OUTPUT.PNG)

Here few changes are made in the source code through which the above output can be obtained. 

The changes are made in the following line- which uses the sample action space for the task to be performed.

**next_state, reward, done, _ = env.step(env.action_space.sample())**

**2. Try the same code with another game like MountainCar-v0(how the scores change? You should be able to analysis the score)**

**CODE SCREENSHOTS :**

![](https://github.com/SindhujaThoutula/Deep-Learning-ICE-7/blob/master/Document/2.1.PNG)

![](https://github.com/SindhujaThoutula/Deep-Learning-ICE-7/blob/master/Document/2.2.PNG)

![](https://github.com/SindhujaThoutula/Deep-Learning-ICE-7/blob/master/Document/2.3.PNG)

**OUTPUT SCREENSHOTS :**

![](https://github.com/SindhujaThoutula/Deep-Learning-ICE-7/blob/master/Document/2.1%20OUTPUT.PNG)

![](https://github.com/SindhujaThoutula/Deep-Learning-ICE-7/blob/master/Document/2.2%20OUTPUT.PNG)

Here few changes are made in the source code through which the above output can be obtained.

**env = gym.make('MountainCar-v0')** 

The changes are made in the following line- which will run the program with game "MountainCar-v0".

**SOURCE CODE :**

https://github.com/SindhujaThoutula/Deep-Learning-ICE-7/tree/master/Source

