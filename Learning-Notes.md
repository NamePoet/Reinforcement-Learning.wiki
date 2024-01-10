Welcome to the Reinforcement-Learning wiki!
# 12.14

昨日遗留事项进展：无

今日事项进展：强化学习理论课学习，学习了State-action value function(Q function)定义，通过Mars rover example的案例，并修改参数，了解了Q关于state和action的变化，进而影响policy的决策。安装NVIDIA驱动以及CUDA Toolkit

今日所遇问题：无

明日安排：学习Bellman Equation，random stochastic environment的理论和应用



# 12.15

昨日遗留事项进展：无

今日事项进展：强化学习理论课学习——学习、熟记、推演、验算*Bellman Equation*在一般情况和Stochastic情况下的区别。了解Total return(Q(s, a)) 由两部分组成，分别是“*reward that you get right away*”和“*gamma times the return you get starting from the next S prime*”；Linux系统NVIDIA驱动安装

今日所遇问题：无

明日安排：Continuous State Spaces章节学习，机器学习基础课学习，Mujoco Linux系统安装



# 12.18

昨日遗留事项进展：无

今日事项进展：强化学习理论课学习——DQN算法，通过Lunar Lander例子，从每一步的x和y的推演，从随机数构建出对Q的估计，再不断更新迭代Q，使Q逼近真实值，这便是DQN的原理。结合了深度学习和神经网络来推导出Q函数。（Deep Q-network）

今日所遇问题：无

明日安排：学习DQN算法的改进点



# 12.19

昨日遗留事项：无

今日事项进展：强化学习DQN算法的改进策略学习：Epsilon-greedy Policy，通过"Exploration"的探索，逐步降低Epsilon的值，使得每一次对Q的估计更加接近真实值，即使每一次的学习降低随机到Bad idea的概率，从而提高整体的学习成功率。通过与监督学习的比较，可以得出强化学习的参数的选取要苛刻的多，因为参数的选择如有偏差，可能会导致训练量相差成百上千倍。

另：在Ubuntu系统成功安装了NVIDIA驱动，Cuda Toolkit以及Mujoco-Py环境。

明日安排：复现DQN算法的Demo，安装Mujoco的Gym开发环境。





# 12.20

昨日遗留事项：无

今日事项进展：Github仓库建立：Reinforcement-Learning，开始从0构建代码。完成了Q function的代码整体框架。写了部分函数的实现。https://github.com/NamePoet/Reinforcement-Learning

今日所遇问题：暂时还不能复现DQN的代码，环境还没在Linux搭好，Linux系统暂时还没有tensorflow、gym、keras，会尽早配置好环境，今天只能在windows上阅读别人的DQN代码以及写一些numpy相关代码。（PS：深度学习还没有系统学习过，如果要尽快构建代码，只能先搭环境跑别人的代码。跑熟练了，才能自己构建。这个方面会在休息日尽快补足进度，暂时还没法急于求成。）

明日安排：在Linux装Gym、tensorflow，再完成一部分Q function的函数实现。把Mini-Patch and soft update方法优化DQN的原理再补足一下。（最近感冒生病了，身体先休息好后，会加快学习的速度）


# 12.25

昨日遗留事项：无

今日事项进展：建立Wiki日志，每日同步更新进度。成功安装torch1.12.1+cu113 ,  成功安装gym 0.23.0 ，并完成CartPole-v1环境搭建，成功运行测试代码。
运行结果如图：![run_gym.png](https://s2.loli.net/2023/12/25/OfKD9YZVHCvucwB.png) 复习Continuous State Spaces项目的Mini-Batch and soft update算法改进

今日所遇问题：无

明日安排：安装cudNN环境，奖励函数、多臂老虎机代码构建，了解上手pytorch代码


# 12.26

昨日遗留事项：无

今日事项进展：多臂老虎机代码开始构建，往仓库提交了Epsilon_greedy_policy.py、get_best_action.py、get_reward.py代码。加深"exploration"和"exploitation"的概念，巩固提升强化学习建模能力

今日所遇问题：无

明日安排：cudNN环境代码运行GPU加速测试，继续构建多臂老虎机代码，学习pytorch模型训练方法。



# 12.27

昨日遗留事项：无

今日事项进展：仓库新建CartPole项目，目的实现尽可能长时间的控制杆子在小车上屹立不倒。经过研究发现，需要借助于Q-learning来构建一个简易的神经网络来训练迭代Q函数，帮助小车逐渐做出更好的决策。今日提交了Q network类、智能体初始化以及select_action的代码。

今日所遇问题：无

明日安排：继续学习pytorch相关工具，逐步构建CartPole项目代码。



# 12.28

昨日遗留事项：无

今日事项进展：torch.Tensor张量学习，新增了更新Q函数的代码，将其打包到QLearningAgent类中。阅读"动态规划与蒙特卡洛"、“强化学习框架”的一些相关文档，补充一些基础知识。

今日所遇问题：无

明日安排：继续学习pytorch模型训练方法，逐步构建CartPole项目代码。



# 12.29

昨日遗留事项：无

今日事项进展：补充神经网络的理论知识，参考文章http://t.csdnimg.cn/KwPlY  。阅读王树森老师《深度强化学习》第二部分DQN的理论部分，巩固理论基础。由于之后训练CartPole需要用到DQN来训练模型，故巩固、补足一些理论来打好地基，有助于之后更无阻地构建代码。

今日所遇问题：无

下周安排：70%时间用于抓牢理论，30%时间构建代码，先把概念吃透，再根据参考书和文档将代码构建起来。



# 1.2

 昨日遗留事项：无

今日事项进展：学习理解Gym环境和智能体之间的接口，分别弄清env.step() 方法返回的next_state、reward、done和info的数据类型为Object、Float、Boolean、Dict，同时了解了Gym的6种环境空间支持：（Box、Discrete、Dict、MultiBinary、MultiDiscrete和Tuple）。继续学习、阅读智能体Q-Learning的构建方法，逐步培养自己的代码逻辑。

今日所遇问题：无

明日安排：把SoftMax选择策略的数学公式和伪代码过渡到Pytorch构建网络模型。



# 1.3

 昨日遗留事项：无

今日事项进展：Softmax选择策略代码构建完成，用Pytorch构建了一个优化器的两层神经网络。

今日所遇问题：无

明日安排：策略函数、最优策略、价值函数数学公式理解，熟记智能体线图。



# 1.4

 昨日遗留事项：无

今日事项进展：用Pytorch完成了第一个深度强化学习网络的构建，体会到了train函数每次训练都会带来不同结果的奥秘，但拟合的最终结果都比较相近。

今日所遇问题：无

明日安排：开始逐步构建Q-Learning深度学习网络。




# 1.5

 昨日遗留事项：无

今日事项进展：用Pytorch构建了Q函数的神经网络模型，定义了损失函数和学习率，构建了优化器，完成了简单的分类神经网络的初步构建。

今日所遇问题：无

明日安排：继续构建Q-Learning深度学习网络，并开始训练。





# 1.10
 昨日遗留事项：无

今日事项进展：补记录使用DQN算法实现CartPole倒立摆的长时间稳定不倒。学习“经验回放”的概念：
经验回放（Experience Replay）是一种用于增强深度强化学习算法效果的技术。它的基本思想是将代理过去的经验存储在缓冲区中，然后在训练过程中随机地从这个缓冲区中抽样，以构成用于训练的小批量样本。

经验回放的主要原理和优势包括：

    样本效率提高： DQN算法通常在与环境的交互中收集到的样本上进行训练，这样可能会导致样本的相关性较高，使得训练过程更容易陷入局部最优。使用经验回放，可以更充分地利用之前的样本，减少样本间的相关性，提高样本效率。

    稳定性提高： 在环境中，样本的分布可能会随着时间的推移而发生变化。如果在训练过程中直接使用新收集的样本，可能会导致训练不稳定。通过经验回放，我们随机地从历史样本中采样，使得训练更加稳定，更有可能收敛到全局最优解。

    降低样本相关性： DQN算法中，连续的样本可能高度相关，而这种相关性可能会导致训练不稳定。通过随机抽样历史经验，可以打破时间上的相关性，减少样本间的依赖。

    更好的收敛性： 经验回放可以防止算法陷入某一种特定经验的波动，使得算法更有可能收敛到全局最优解，而不是只是在某个特定时期的局部最优解。

在DQN算法中，通过引入经验回放，可以有效地提高算法的性能和稳定性，特别是在应对非平稳（non-stationary）环境和样本的时候。这使得深度强化学习算法能够更好地适应各种环境，并在更多的任务上表现优越。


今日通过增加训练量和训练时间提升了算法性能，同时尝试加入经验回放的代码段，来让算法记忆过去训练较优的情况，目前仍在调试中，后续也会尝试修改超参数和经验回放参数。



今日所遇问题：无

明日安排：继续学习、领悟经验回放和目标网络的相关概念和原理用于优化DQN算法。

