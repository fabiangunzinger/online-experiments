# Low power

Even in companies with a large customer base, power is often a challenge in practice because:
- Exposure to a new feature is low
- Population of interest is small
- Small effect sizes can be of interest

## The problem with low power

- Truth inflation: underpowered studies only find a significant effect it the effect size is larger than the true effect size, leading to inflated claims of effect sizes.

## Frameworks to think about low power and remedies


### Causes and remedies (from larsen2023statistical)

- Small effects
	- [[variance_reduction]]
	- [[#Increase treatment intensity]]
- Subset of the population is of interest
	- [[triggered_analysis]]
- Specific customer segments is of interest
	- [[heterogeneous_treatment_effects]]

### Power formula

- Power is determined by (ways to change them)
	- Alpha
		- [[experiment_configuration]]
		- [[#One-sided test]]
	- Beta
		- [[experiment_configuration]]
	- MDE
		- [[experiment_configuration]]
		- [[triggered_analysis]]
		- [[#Increase treatment intensity]]
	- Sample size
	
	- Allocation fraction
		- Unbalanced samples
		-  Show why with many treatment variants, higher share in control is better

	- Outcome metric variance
		- [[metrics]] – chose metric with lower variance
		- [[variance_reduction]]


### One-sided test

Effect of one-sided testing on required sample size.

In general:
$$
N =  \frac{(t_a + t_{1-\kappa})^2}{P(1-P)}\left(\frac{\sigma}{\delta}\right)^2
$$

For $\alpha = 0.05$, we have $t_{\alpha}^{ts} = 1.96$ and $t_{\alpha}^{os} = 1.64$, while for $\kappa = 0.8$ we have $t_{1 - \kappa} = 0.84$. Hence:
$$
\frac{N^{os}}{N^{ts}} = \frac{ (1.64 + 0.84)^2}{(1.96 + 0.84)^2} = \frac{6.2}{7.84} = 0.79
$$

Hence, for given levels of power and significance, a one-sided test requires about 21 percent fewer observations.


### Increase treatment intensity

- Make treatment stronger (if possible)
