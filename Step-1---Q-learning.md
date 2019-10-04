In this step a Q-learning algorithm will be implemented to control the snake. This will involve the **agent**, a number of states **S** and a number of actions per state **A**.

The agent will trasnition from **S0** to new **S1** by a chocie of best action **a** for that state (a∈A). When **a** is chosen the agent will recieve a reward **r**. The goal of the agent is to choose **a** such that **r** is maximised.

In our case the state will consist of the relative positions of the snake's head to it's last body piece and the relative position of the snake's head to the food. This is enclosed in a tuple **((x1,y1),(x2,y2))**. The agent recieves a negative reward of **-1** for colliding with itself and positive reward of **1** for colliding with the food. In addition to this for every state the euclidian distance from the snake's head to the food is calculated and if the snake does not get closer to the food (and did not collide with itself or food) an negative reward of **-0.1** is given.

In addition to this there are pre set values- the learning rate (**l**), the discount factor (**d**) and the randomness factor (**rf**). We proceed as follows: select the current state, if the randomness factor kicks in, take a random action, if not, take action from q-table, recieve reward, update q-table using q-learning formula.

Qnew = (1-**l**)*Qold + **l***(**r** + **d***max(Qestimate))

Using these the algorithm calculates the appropriate q-values to **a** of **s** and updates the q-table. After a training period this table is used to control the snake.