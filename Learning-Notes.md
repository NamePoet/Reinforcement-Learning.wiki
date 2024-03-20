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



# 1.13
 昨日遗留事项：无

今日事项进展：写了一个方法测试倒立摆平稳不到的平均时间(step)，我的模型目前是平均每轮120step左右，maxstep设置的是500，有很多优化的空间。目前可能的原因是探索和利用的平衡优化的不够好，同时经验回放的改进代码还没修改完成，周末会进一步探究。同时把经验回放的原理再深挖一下，在经验回放部分理论仍有欠缺的地方，在这方面会补充改进一下。

![ave_step.png](https://s2.loli.net/2024/01/13/8PUuJ3rxyoYIZsd.png)

今日所遇问题：无

明日安排：继续补充理论知识，同时构建代码。




# 1.15
昨日遗留事项：无

今日事项进展：今日阅读了一些关于“探索和利用”相关知识点的技术文章，同时通过修改超参数把epsilon的值从0.995降到0.99，使智能体增加一些对过往经验的“利用”，减少一定的探索，通过数十次实验对比，发现整体上平均能在每轮游戏中不倒的效率提升了18%，从120step增长至135step，同时我也适当增加了训练轮次，从每次训练500个episode到每次训练1000个episode，实验过程发现，在800episode轮次时智能体的回报率最高，约有平均300step，在800episode至1000episode时，智能体可能由于过拟合，而导致平均回报率有回落，关于这个现象我还会阅读更多理论书籍和代码寻找原因进行优化。同时理论方面还有很多地方需要学习，比如双DQN算法、演员-评论家算法等，这些都可以用于提升代码质量，优化训练效果。

今日所遇问题：无

明日安排：回顾马尔科夫决策，学习策略-梯度算法。



# 1.17
 昨日遗留事项：无

今日事项进展：学习了策略-梯度算法中的典型案例：REINFORCE算法 (（REward Increment = Nonnegative Factor × Offset Reinforcement × Characteristic Eligibility），了解其本质是对策略的参数进行梯度上升优化，使得在给定状态下选择动作的概率更有可能导致累积奖励的增加。   同时构建了相应的REINFORCE算法Python代码的Class，已push到Github仓库。

    定义策略： 首先，选择一个用于执行动作的策略。策略通常由一组参数来参数化，可以是神经网络、线性模型等。策略表示了在给定状态下选择动作的概率分布。

    收集经验： 在环境中与代理进行交互，执行策略生成动作，观察环境的反馈（奖励信号），并收集这些经验数据。

    计算梯度： 使用收集到的经验数据计算策略关于参数的梯度。这里的目标是使得策略参数朝着最大化累积奖励的方向更新。

    更新策略参数： 使用梯度上升法来更新策略参数：


今日所遇问题：无

明日安排：学习演员-评论家算法




# 1.20
 昨日遗留事项：无

今日事项进展：

1. 学习了解了REINFORCE算法的局限性，  
**高方差**：REINFORCE算法通常具有较高的方差，这意味着在不同的训练迭代中，同样的策略可能导致不同的更新。这种不稳定性使得算法更难以收敛，并且可能需要更长时间的训练；  
**梯度估计的不准确性：** 策略梯度方法的一个关键问题是对策略梯度的估计通常具有较高的方差，导致不准确的梯度估计。这可能导致算法收敛缓慢，或者在训练过程中发生不稳定的情况；  
**样本效率低：** REINFORCE通常需要大量的样本来进行训练，尤其是在面对高维度状态空间或动作空间时。这使得算法在现实世界的复杂环境中的应用受到限制，因为收集大量样本可能是昂贵和耗时的；  
**延迟奖励的问题：** REINFORCE算法对于延迟奖励的处理较为困难。由于它是基于累积奖励的梯度更新，当延迟的奖励与当前决策之间存在较大的时间间隔时，算法可能难以有效地学习到正确的策略；  
**不适用于部分可观测问题：** 当环境的状态不完全可观测时，即部分可观测问题，REINFORCE算法的性能可能受到影响。这是因为该算法使用整个轨迹的累积奖励，而部分可观测性可能导致对环境的完整信息缺失。  

2.学习演员-评论家算法：  
![actor-critic.png](https://s2.loli.net/2024/01/20/ZWfpgwJjtbTk9zY.png)  
它结合了策略梯度方法（演员）和值函数方法（评论家）。演员负责学习策略，即在给定状态下选择动作的概率分布，而评论家负责估计这个策略的值函数，即衡量在某个状态下执行该策略的预期累积奖励。

演员-评论家算法的基本思想是**通过演员更新策略，使其更好地适应环境，并通过评论家提供的值函数估计指导演员的学习过程。** 

构建演员-评论家算法伪代码：  
```
gamma = 0.9  
for i in epochs:    
    state = environment.get_state()  
    value = critic(state)  
    policy = actor(state)  
    action = policy.sample()  
    next_state, reward = environment.take_action()  
    value_next = critic(next_state)  
    advantage = reward + (gamma * value_next-value)  
    loss = -1 * policy.logprob(action) * advantage  
    minimize(loss)  
```
今日所遇问题：无

明日安排：将伪代码转为pytorch代码，结合到Cartpole项目中。



# 1.22
研读论文：  
**Playing Atari with Deep Reinforcement Learning**
* Mnih, V., Kavukcuoglu, K., Silver, D., et al.  
* 论文链接：arXiv:1312.5602  

背景：通过使用Bellman方程作为迭代更新来估计动作值函数。通过随机梯度下降来优化损失函数。

解决问题：使用深度学习卷积神经网络和Q Learning的结合(DQN)从复杂强化学习环境中的原始视频数据中学习成功的控制策略，实现了7个Atari 2600 games中6个优于以往的强化学习算法，3个游戏中超过了人类专家。

解决方法：**用Q-Learning的一个变体训练一个卷积神经网络，其输入是原始像素，其输出是一个估计未来奖励的价值函数**  
具体网络架构：神经网络的输入由φ产生的一张84 × 84 × 4的图像组成。第一个隐藏层将16个步长为4的8 × 8滤波器与输入图像进行卷积，并应用整流非线性[10,18]。第二层隐藏层卷积32个4 × 4滤波器，步幅为2，然后是整流非线性。最后一个隐藏层是完全连接的，由256个整流器单元组成。输出层是一个完全连接的线性层，每个有效的操作都有一个输出。在所考虑的游戏中，有效行动的数量在4到18个之间。

结论：文章提出了一种新的用于强化学习的深度学习模型(DQN)，并展示了它在仅使用原始像素作为输入的情况下掌握Atari 2600电脑游戏的控制策略的能力。该方法在不修改超参数以及网络架构的前提下，在测试的7款游戏中有6款获得了最先进的结果，同时该方法有一定的普适性，可应用于更多的相关游戏中。



# 1.24 
继续分析论文Playing Atari with Deep Reinforcement Learning

分析伪代码：
Deep Q-learning with Experience Replay  

![DQN Algorithm.png](https://s2.loli.net/2024/01/24/EXhe6koJNDUBKb2.png)  

算法的核心思想: 通过经验回放来存储和重新利用过去的经验，以减少样本间的相关性，提高训练的稳定性。算法使用 Q 学习目标，通过梯度下降来更新 Q 值网络。




# 1.26
任务：用mujoco做一个杆，给定终点，无论杆子的状态如何，设计一个算法让杆子到达终点。输入： 杆子末端的起点，杆子末端要到达的终点。

调研方法list： 
 
    1.经典控制算法：PID控制
        优点： 简单易实现，对于简单的控制任务效果良好。
        缺点： 对于复杂、非线性系统的建模可能不够灵活，需要手动调整参数。

    2.强化学习算法：Deep Deterministic Policy Gradient (DDPG)
        优点： 适用于连续动作空间，可以处理复杂的非线性动力学系统。
        缺点： 对超参数敏感，训练时间可能较长，需要大量样本。

    3.逆动力学方法：使用神经网络逆模型
        优点： 通过学习系统的逆动力学模型，可以直接生成控制输入。
        缺点： 需要大量的训练数据，对模型精度敏感。

    4.路径规划方法：RRT (Rapidly Exploring Random Trees)
        优点： 可以在复杂环境中进行路径规划，避免碰撞。
        缺点： 可能不够适用于高维状态空间，对动力学系统建模要求较高。

    5.模型预测控制（MPC）
        优点： 通过预测未来状态来优化当前控制策略，适用于非线性系统。
        缺点： 需要计算复杂的预测模型，计算开销较大。

    6.基于经验的控制方法：基于专家经验的控制器
        优点： 可以利用领域专家的知识设计控制器。
        缺点： 对于复杂系统，可能需要大量的专家经验。

```
import numpy as np
import torch
import torch.nn as nn
import torch.nn.functional as F
import torch.optim as optim
from torch.distributions import Normal
from collections import deque
import random
import gym
import matplotlib.pyplot as plt

# Set random seeds for reproducibility
torch.manual_seed(0)
np.random.seed(0)
random.seed(0)

# Hyperparameters
gamma = 0.99  # discount factor
tau = 1e-3  # for soft update of target parameters
lr_actor = 1e-4  # learning rate of the actor
lr_critic = 1e-3  # learning rate of the critic
weight_decay = 0.0  # L2 weight decay
n_episodes = 200  # number of episodes
max_steps = 1000  # max steps per episode
batch_size = 64  # size of the batch
buffer_size = 100000  # size of the replay buffer
start_train = 1000  # number of experiences stored in the replay buffer before training begins


# DDPG Networks
class Actor(nn.Module):
    def __init__(self, state_dim, action_dim, max_action):
        super(Actor, self).__init__()
        self.l1 = nn.Linear(state_dim, 64)
        self.l2 = nn.Linear(64, 32)
        self.l3 = nn.Linear(32, action_dim)
        self.max_action = max_action

    def forward(self, state):
        a = F.relu(self.l1(state))
        a = F.relu(self.l2(a))
        return self.max_action * torch.tanh(self.l3(a))


class Critic(nn.Module):
    def __init__(self, state_dim, action_dim):
        super(Critic, self).__init__()
        self.l1 = nn.Linear(state_dim + action_dim, 64)
        self.l2 = nn.Linear(64, 32)
        self.l3 = nn.Linear(32, 1)

    def forward(self, state, action):
        q = torch.cat([state, action], 1)
        q = F.relu(self.l1(q))
        q = F.relu(self.l2(q))
        return self.l3(q)


# Environment
env = gym.make('Hopper-v3')
state_dim = env.observation_space.shape[0]
action_dim = env.action_space.shape[0]
max_action = float(env.action_space.high[0])

# Initialize networks
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
actor = Actor(state_dim, action_dim, max_action).to(device)
actor_target = Actor(state_dim, action_dim, max_action).to(device)
actor_target.load_state_dict(actor.state_dict())

critic = Critic(state_dim, action_dim).to(device)
critic_target = Critic(state_dim, action_dim).to(device)
critic_target.load_state_dict(critic.state_dict())

# Optimizers
optimizer_actor = optim.Adam(actor.parameters(), lr=lr_actor, weight_decay=weight_decay)
optimizer_critic = optim.Adam(critic.parameters(), lr=lr_critic, weight_decay=weight_decay)

# Replay buffer
replay_buffer = deque(maxlen=buffer_size)

# Noise
noise = Normal(0, 0.1)

# Training loop
for episode in range(n_episodes):
    state = env.reset()
    episode_reward = 0
    for step in range(max_steps):
        # Select action
        state_tensor = torch.FloatTensor(state).unsqueeze(0).to(device)
        action = actor(state_tensor).detach().cpu().numpy()[0]
        action += noise.sample(action.shape).numpy()
        action = np.clip(action, -max_action, max_action)

        # Perform action
        next_state, reward, done, _ = env.step(action)

        # Store experience
        replay_buffer.append((state, action, next_state, reward, done))

        # Learn
        if len(replay_buffer) > start_train:
            # Sample batch
            batch = random.sample(replay_buffer, batch_size)
            state_batch, action_batch, next_state_batch, reward_batch, done_batch = zip(*batch)

            # Calculate Q values
            with torch.no_grad():
                next_state_array = np.array(next_state_batch)
                next_action = actor_target(torch.FloatTensor(next_state_array).to(device))
                next_q = critic_target(torch.FloatTensor(next_state_array).to(device), next_action)
                done_batch_tensor = torch.FloatTensor(done_batch).to(device)
                reward_batch_tensor = torch.FloatTensor(reward_batch).to(device)
                target_q = reward_batch_tensor + (1 - done_batch_tensor) * gamma * next_q.view(-1)

            # Update Critic
            current_q = critic(torch.FloatTensor(state_batch).to(device), torch.FloatTensor(action_batch).to(device))
            loss_critic = F.mse_loss(current_q, target_q.detach())
            optimizer_critic.zero_grad()
            loss_critic.backward()
            optimizer_critic.step()

            # Update Actor
            actor_loss = -critic(torch.FloatTensor(state_batch).to(device),
                                 actor(torch.FloatTensor(state_batch).to(device))).mean()
            optimizer_actor.zero_grad()
            actor_loss.backward()
            optimizer_actor.step()

            # Soft update target networks
            for param, target_param in zip(critic.parameters(), critic_target.parameters()):
                target_param.data.copy_(tau * param.data + (1 - tau) * target_param.data)

            for param, target_param in zip(actor.parameters(), actor_target.parameters()):
                target_param.data.copy_(tau * param.data + (1 - tau) * target_param.data)

        state = next_state
        episode_reward += reward

        if done:
            break

    print(f"Episode {episode} | Reward: {episode_reward}")

    # Test code with a specific range for starting and ending points
    start_range = [-10.0, -3.0]  # Example starting point range
    end_range = [3.0, 10.0]  # Example ending point range

    # Randomly sample starting and ending points within the specified ranges
    start_point_test = np.random.uniform(start_range[0], start_range[1])
    end_point_test = np.random.uniform(end_range[0], end_range[1])

    # Render environment only for every 10 episodes during testing
    if episode % 10 == 0:
        start_point_test = np.random.uniform(start_range[0], start_range[1])
        end_point_test = np.random.uniform(end_range[0], end_range[1])

        state = env.reset()
        done = False
        success = False
        while not done:
            state_tensor = torch.FloatTensor(state).unsqueeze(0).to(device)
            action = actor(state_tensor).detach().cpu().numpy()[0]
            next_state, _, done, success = env.step(action)

            # Manually set the starting and ending points for testing
            next_state[0] = start_point_test
            next_state[1] = end_point_test

            # Render environment only during testing
            if episode % 10 == 0:
                env.render()
        # Print success or failure message
        if success:
            print("Testing Successful! Agent reached the goal.")
        else:
            print("Testing Failed! Agent did not reach the goal.")

# Reset state and done for any subsequent code
# state = env.reset()
# done = False

env.close()


```



# 1.28
昨日遗留事项：无

今日事项进展：  

         任务：用Mujoco做一个二连杆，给定三维空间终点，使这个杆子到达终点。
          
         算法采用：模型预测控制（Model Predictive Control, MPC）方法。MPC是一种在每个时间步优化控制序列的方法，通过模型的预测来选择最优的控制动作。

         完成了xml环境构建如下：  
![two rod env.png](https://s2.loli.net/2024/01/29/9cmrla2SEnsvQg7.png)  
         每个连杆由一个旋转关节连接，用<joint>元素描述。 <motor> 元素定义了关节的驱动器，可以在控制中使用。

今日所遇问题：无

明日安排：构建MPC算法的Python代码实现



# 1.31
昨日遗留事项：无

今日事项进展：**调研并学习了MPC算法** 同时构建了初步的MPC Python代码

在强化学习中，MPC（Model Predictive Control，模型预测控制）是一种策略优化方法，它结合了模型预测和控制的思想。MPC算法在每个决策点上通过优化一个未来时序的控制序列，来选择当前时刻的最佳行动。它基于对环境动态的模型进行预测，然后选择能够最大化预测性能的行动。

MPC的基本思想是：

    模型预测： 建立对环境动态的数学模型，用这个模型来预测未来状态的演变。

    控制序列优化： 在每个决策点上，通过对未来时序的控制序列进行优化，选择一个当前时刻的最佳控制动作。

    执行： 执行最优控制动作，更新系统状态，并进入下一个决策点。

MPC通常适用于具有动态系统模型的问题，并且需要在操作中考虑未来一系列的决策。  

![MPC.png](https://s2.loli.net/2024/01/31/eoFx6ZOLHknGBtR.png)

今日所遇问题：无

明日安排：继续构建代码


# 2.19
昨日遗留事项：继续做三维空间二两杆A点运动到B点的项目

今日事项进展：尝试了新的方法，考虑到MPC方法受限于二维坐标的缺点，重新采用DQN方法，并重新设计了二连杆模型开始调试代码。目前代码完成进度达75%，后续进行完善和修改。代码上传到了仓库中Two_link_Arm文件夹下  
![图片.png](https://s2.loli.net/2024/02/19/21CAsSQfTayUmRG.png)

今日所遇问题：RuntimeError: mat1 and mat2 shapes cannot be multiplied (1x4 and 2x128)输入的维度与第一层全连接层的权重矩阵的维度不匹配。需要调整模型结构或者输入数据

明日安排：继续开展此项目


# 2.26
昨日遗留事项：继续推进三维空间二连杆A点运动到B点的项目

今日事项进展：研读Neural Network Dynamics for Model-Based Deep Reinforcement Learning with Model-Free Fine-Tuning (https://arxiv.org/abs/1708.02596) 这篇论文，了解DeepMPC的算法大概，同时在反复调试代码过程中发现矩阵Mat1和Mat2相乘维度出错的原因是检查出自己的XML模型建模有问题，不是DQN代码的问题。所以只能重新开始设计XML建模，目前进度是30%。然后发现在参考XML Reference官方文档时，参考的 https://zhuanlan.zhihu.com/p/143983506 专栏里的模型部分特征参数已经不再支持，所以目前在看官方文档，还有一段时间才能看完，目前在逐渐推进这个项目，打牢地基，再构建代码。

今日所遇问题：无

明日安排：先看完https://mujoco.readthedocs.io/en/stable/XMLreference.html    XML Reference相关，然后再看API Reference，以免直接套DQN代码模板时修复不了各种bug。



# 2.29
昨日遗留事项：XML API Reference网页学习，但官网示例难复现。不知道是否因为版本更新的原因有些同样的代码在本地就没法可视化。

今日事项进展：把motion_planning_frame_planning.cpp, ros.org>MoveGroupInterface，zijijiedu.cpp都看了一遍，有代码的都看过添加了注释，ROS的C代码实现是将每一步动作都封装成函数来实现，也是调API的过程，以前在虚拟机装过ROS，但双系统的Linux机器还没装，需要的话再装一下我跑代码。

今日所遇问题：目前在花时间把XML模型完成好，还需要一些时间，难点在于网上有关XML建模几乎是没有教程，或者有些教程API Arributes等组件属性是过时的，得磨官方文档才能出来。预计2周内完成建模。

明日+周末安排：推进XML模型，还是打算尝试用DQN或者MPC强化学习方法来实现，但是得一步一步来，算法看过的模版不少了，我预测的难点可能在于结合模型会有困难，但算法本身其实不难理解。


# 3.3
昨日遗留事项：三维空间二连杆

今日事项进展：把moveit_ros的motion_planning_frame_planning.cpp尝试转换成了python代码，体会了如何用python代码构建三维笛卡尔坐标系中点方位运动的编程。  
![ROS_py.png](https://s2.loli.net/2024/03/04/QHYLjZGa7CSg6mb.png)

今日所遇问题：电脑中缺少一些使用ROS库，暂不能验证代码的鲁棒性，但已积累了物体运动编程的一点经验。

明日安排：推进XML模型，继续尝试用DQN或者MPC强化学习方法来实现。


# 3.6
昨日遗留事项：三维空间二连杆

今日事项进展： XML建模有了初步进展，在Python测试代码中终于没有参数的报错，但后续仍需要进行可视化测试，目前joint节点坐标输出正常。  
![图片.png](https://s2.loli.net/2024/03/06/YTAthHQScgfUovk.png)

今日所遇问题：项目方面无问题，linux系统方面有了经验，就是部分USB设备在Windows上支持，但是可能在不支持的Linux系统上会阻碍开机进程。

明日安排：继续做二连杆项目，周五的进度我打算在周日汇报，因为周五妇女节我们请了假，爸妈要带我出去旅游一下。



# 3.20
昨日遗留事项：三维空间二连杆XML模型优化

今日事项进展：基本完成了二连杆从一个点运动到另一个点的任务 (运动状态是随机的)  初始点设为全0 (0,0,0,0,0,0)

今日所遇问题：有很多可以优化的方向，项目雏形完成了
![图片.png](https://s2.loli.net/2024/03/20/LF1G2ANvXeQjpEl.png)


明日安排：继续研读新的算法，推进新的工作安排