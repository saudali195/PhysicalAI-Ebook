## Formulas for Chapter 6

### Neural Network Activation Function (ReLU)
$$f(x) = \max(0, x)$$

### Convolution Operation for Feature Extraction
$$(f * g)(t) = \int_{-\infty}^{\infty} f(\tau) g(t - \tau) d\tau$$

For discrete signals:
$$(f * g)[n] = \sum_{m=-\infty}^{\infty} f[m] g[n-m]$$

### Softmax Function for Classification
$$\sigma(z_i) = \frac{e^{z_i}}{\sum_{j=1}^{K} e^{z_j}}$$

Where $z_i$ is the input for class $i$, and there are $K$ classes.

### Cost Function (Mean Squared Error)
$$J(\theta) = \frac{1}{2m} \sum_{i=1}^{m} (h_\theta(x^{(i)}) - y^{(i)})^2$$

Where $h_\theta$ is the hypothesis function, $x^{(i)}$ is the input, $y^{(i)}$ is the true output, and $m$ is the number of training examples.

### Gradient Descent Update Rule
$$\theta_j := \theta_j - \alpha \frac{\partial}{\partial \theta_j} J(\theta)$$

Where $\alpha$ is the learning rate.

### Q-Learning Update Rule (Reinforcement Learning)
$$Q(s, a) \leftarrow Q(s, a) + \alpha [r + \gamma \max_{a'} Q(s', a') - Q(s, a)]$$

Where $s$ is the state, $a$ is the action, $r$ is the reward, $\alpha$ is the learning rate, and $\gamma$ is the discount factor.

### Policy Gradient (REINFORCE Algorithm)
$$\nabla J(\theta) = \mathbb{E}[\nabla_\theta \log \pi_\theta(a|s) G_t]$$

Where $\pi_\theta(a|s)$ is the policy, and $G_t$ is the return from time step $t$.