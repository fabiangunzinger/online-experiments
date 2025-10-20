# Simpson's paradox


Notes

- [Deng](https://alexdeng.github.io/causal/simpson.html) resolves the seeming paradox in the clearest possible way: pointing out that it's a paradox only if you mistake correlation for causation.

- Mathematically, what we observe is simply the fact that


- We always have two dimensions

  1. Aggregation dimension (kidney stone size, department, experiment days)

  2. Treatment dimension (treatment, gender, variant)

- What we need for "pararox" to occur:

  1. Diffrent success rates across aggregation dimension (one kidney stone type harder to treat, one department harder to get into, one day of experimentation with higher CTR)

  2. Different proportions of exposure for different treatments (one treatment disproportionally used to treat one kidney stone type, women disproportionally applying to certain departments, disproportionate treatment exposure on a certain day)

So, can the paradox occur in randomised experiments?

- 1. above is possible (likely)
- 2. Only possible with unequal split

So, in a standard 50/50 AB test, there is no possibility of a Simpson's paradox (not possible that iOS, Android, Web all show A > B and aggreagate has B > A). Examples where it can happen:

- Experiment rolled out with 10/90 split before moving to 50/50 split (can happen only if during 10/90 period outcome metric level different from 50/50 period, which is most plausible if periods are days, so that, say one day has higher purchases overall)

- Version of above: different assignment split between countries: 10/90 in Germany, 50/50 in Spain. Now again, we could have paradox if outcome metric levels were different in those countries.

- Oversampling of certain users (e.g. users with niche browsers, so that mainstream browsers have 50/50 split, while niche browsers have 90/10 split).

- Undersample high-value customers (E.g. non VIPs split 50/50, VIPs split 1/99). Now, again, if outcome metric levels are different, then paradox can occur.




Old notes




todo

- Imbens and Rubin chapter on Lord's paradox

- pearl2016lords: Great discussion of Lord's paradox, with reference to Rubin and Holland article on the subject (holland1982lords), and reference to interesting articles on Simpson's paradox (references 1 and 2).

- Look at this: https://rworks.dev/posts/simpsons-paradox/

- Look at: https://alexdeng.github.io/causal/simpson.html

- What are the necessary and sufficient conditions for the paradox to occur (the test for us understanding this will be to be able to reproduce a simple example on the spot – as is done brilliantly in youtube video linked below)

- Understand Wasserman's point that problem is imprecision in how we describe conditional statements with langauge

- see ding2023 p.11 for graphical representation

- Simpson's paradox happens due to a kind of omitted variable bias.

- It can occur if pooling data overlooks a confounding driver of the data generation that affects the data in specific ways.

- In particular, the underlying data needs to be such that:

  1. Outcomes differ by the level of the confounding variable

  2. The difference in outcome between these levels is larger than the differences in outcome within each level

- This is very abstract -- I'm aiming to rewrite this over time.

- The paradox has two classic manifestations: frequency Tables and correlations.

- For frequency Tables, classic examples are listed on [Wikipedia](https://en.wikipedia.org/wiki/Simpson%27s_paradox#Examples). Notice that in all the examples, the difference in outcomes between levels of the confounder (departments, stone size, and year) is much larger than the differences between the groups of interest (men and women, treatments, batters) at any given level of the confounder.

- For correlations, the below gif makes things very clear.

![Pace~svwiki, CC BY-SA 4.0 <https://creativecommons.org/licenses/by-sa/4.0>, via Wikimedia Commons](../inputs/simpsons_paradox.gif)

Useful resources
- Excellent small example [https://www.youtube.com/watch?v=ebEkn-BiW5k](https://www.youtube.com/watch?v=ebEkn-BiW5k)
- Relevant section in Wasserman's All of Statistics (where he points out that the key is really that language doesn't precisely express conditional statements)



Examples:

- Women appear to have lower acceptance rates at Berkeley than men because they disproportionally apply to departments with lower acceptance rates.

- A medication appears to harm patients overall even though it benefits each subgroup because it is only given to patients who are very sick.

- Wisconsin outperforms Texas in standardised test scores but underperforms when looking at each socioeconomic group separately because Texas has more students from disadvantaged socioeconomic groups.


- The paradox has two classic manifestations: frequency Tables and correlations.

- For frequency Tables, classic examples are listed on [Wikipedia](https://en.wikipedia.org/wiki/Simpson%27s_paradox#Examples). Notice that in all the examples, the difference in outcomes between levels of the confounder (departments, stone size, and year) is much larger than the differences between the groups of interest (men and women, treatments, batters) at any given level of the confounder.

- For correlations, the below gif makes things very clear.

![Pace~svwiki, CC BY-SA 4.0 <https://creativecommons.org/licenses/by-sa/4.0>, via Wikimedia Commons](../inputs/simpsons_paradox.gif)


- The above definition makes clear that it's only a problem if there is an omitted variable that drives both assignment and outcome.

- Hence, as a corollary, in a random experiment, where treatment assignment is random, changing allocation proportions isn't an issue if assignment is truly random throughout.


## Q&A

Questions

1. 



Answers

1. 
