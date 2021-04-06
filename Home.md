Welcome to the T.E.A. wiki!

This serves to provide some information about the T.E.A.'s inner workings and general FAQs.

# FAQ

> **Can you summarize why T.E.A. was developed and what the main steps for target insertion with T.E.A. are?**

The T.E.A. was developed to aid stimulus generation for eye-tracking experiments on visual search in images of real-world scenes. In our experiments, the target was a letter (e.g., a “T”). The T.E.A. allows researchers to (a) better control for target salience (Clayden, Fisher, & Nuthmann, 2020), and (b) to manipulate the salience of the target (Nuthmann, Clayden, & Fisher, 2021). 
To evaluate salience, we used a simple local contrast measure; that is, a version of root-mean-square (RMS) contrast. Simply put, we stuck in the T in every possible location (see upper panel in below video) and calculated how much it would stand out from the scene background. The RMS contrast Mo was calculated at each position. Afterwards, the target was inserted and the RMS contrast Mw was computed at each position. By computing ∆C=M_w-M_o at each pixel, we obtained an image map comprising the contrast difference values within the image (see video). Details are provided in the two publications.


[![T.E.A. Video](https://i.imgur.com/c53OGj1.png)](https://youtu.be/auhtaLp6oIc)

For the experiments reported in Clayden et al. (2020) we determined a common position for letter targets of four different sizes. To this end, we first calculated the contrast difference map for each target size (see panels e to h in Figure 1, for the example image in panel a). Next, the four resultant maps were summed together to obtain a final summed contrast difference map (scdm), see Figure 1b. Finally, we used the distribution of values from the summed contrast difference map to determine a single location for all four target sizes (Figure 1c). The critical value was the median of the distribution. Thus, the target was inserted at a position with a median change in contrast.

![T.E.A. workings](https://i.imgur.com/h3ivgZE.png)
Figure 1. T.E.A. workings. For the first image in the set (a) the figure shows the four contrast difference maps (lighter means greater contrast) for the different target sizes, (e) to (h), along with the summed contrast difference map (b). (c) Distribution of pixel values in (b), with the vertical line representing the median value. (d) Distributions of pixel values in (e) to (h), with vertical lines representing the median values. Note. The median in (c) is larger (by about a factor of 4) than the medians in (d) because it was obtained from the summed map.


> **If I don’t want to manipulate properties of the target, most of all its visual salience, why should I be using T.E.A. rather than just choosing a target position randomly?**

To address this issue, we ran simulations in which target positions were chosen randomly. The 120 scenes from Experiment 1 by Clayden et al. (2020) were used. In Figure 2, we compare a single run (a) with the mean across 500 runs (b). In Figure 2a, 0 on the y-axis represents the mean value of the summed contrast difference map for a given scene image (x-axis). Moreover, for each scene the red dot marks the deviation of the median value from the mean value; for most scenes, the median is smaller than the mean (which happens when distributions are positively skewed). For each scene, the blue dot represents the value of the summed contrast difference map at the randomly chosen target position. Across scenes, the values are distributed fairly widely around the mean, which implies that random target placement is associated with a larger variance in target salience, as would be expected. Figure 2b shows that target salience converges towards the mean of the summed contrast difference map when repeating random target placement multiple times (here: n = 500) and taking the average.

![Single run of target positions with mean across 500 runs](https://i.imgur.com/1VRhZX3.png)


> **Choosing target positions with T.E.A. may differ from random target placement in that T.E.A. may bias candidate target locations to very specific regions: corners of walls, edges of square objects (tables, cabinets, etc.)**  

Using a custom-made visualization script, we manually inspected all (quartets of) scenes used in Clayden et al. (2020). It does happen, of course, that targets were inserted close to corners or edges (see scenes 12 and 77 in Figure 2 below). However, this didn’t happen systematically, see for example scenes 19 and 120 in below figure. 

![Four example scenes with XL targets from exp1, with their CDMs and distribution values](https://i.imgur.com/DlkFuDx.png)
Figure 3. Four example scenes with XL-targets from Experiment 1 (upper row); the corresponding summed contrast difference maps, with red dots representing the position of the target (middle row); distributions of values in the maps, with vertical lines representing median values (bottom row).


> **Relatedly, there could be anisotropies in candidate locations based on target size and scene characteristics.**

For the two experiments reported in Clayden et al. (2020), we plotted the distributions of target positions. For a given experiment, the distribution reveals broad coverage (Figure 4 below); note that the algorithm spared the central area marked by the red circle on purpose. 

![Distribution of target positions for the 120 scenes used in Experiment 1 (a) and the 128 scenes used in Experiment 2 (b).](https://i.imgur.com/yPXmLJN.png)

Figure 4. Distribution of target positions for the 120 scenes used in Experiment 1 (a) and the 128 scenes used in Experiment 2 (b).

In a next step, we calculated target positions based on the individual contrast difference maps per target size (Experiment 1). Again, the resulting distributions reveal broad coverage with no apparent anisotropies (Figure 5 below).

![Distribution of target positions per target size, calculated for the 120 scenes used in Experiment 1.](https://i.imgur.com/Hz8pPsB.png)

Figure 5. Distribution of target positions per target size, calculated for the 120 scenes used in Experiment 1.

> **How can I manipulate the salience of the target using T.E.A., and what do I need to consider?**

In our own experiments, the criteria for choosing the low and high salient regions in a given scene were the lower and upper quartile changes in local contrast when inserting the letter into the scene (Nuthmann et al., 2021). In Experiment 1 in Nuthmann et al. (2021) we additionally compared small and large targets, which is why the summed contrast difference map was used to determine suitable positions for targets of low and high visual salience (Figure 6, upper row).

We strongly advise users to always check the output of the T.E.A. via manual inspection. The manipulated scenes used for the experiments reported in Nuthmann et al. (2021) included a few scenes for which participants had difficulty finding the low-salience target. Figure 6 shows three scenes that were excluded from analysis because the small low-salience target was practically invisible to the human eye. In the left scene, the inserted T looked like an additional leg of a chair (Figure 6, bottom row, left panel, blue squares). The grayscale version of the middle scene contained a lot of dark regions, making it less suitable for the purpose of our experiments. For the right scene, the distribution of pixels in the (summed) contrast difference map was even more biased towards dark pixels. Given the asymmetric distribution, the lower quartile corresponded to a location in the scene where the small black target letter was not visible. If the manipulated scenes are checked by the user prior to the experiment, less suitable scenes can be excluded and/or target positions adjusted if necessary.

![](https://github.com/AdamClayden93/tea/blob/master/TEA_invisible_small_low-salience_targets_histXYlim.png) Figure 6. Three scenes with invisible low-salience targets, which were excluded from analysis in Nuthmann et al. (2021). Upper row: summed contrast difference maps, whereby blue and red dots represent the positions of the low- and high-salience targets, respectively. Second row: distributions of values in the summed contrast difference maps, whereby the vertical lines mark the lower (blue) and upper (red) quartiles of the distribution. Third row: scene image with the small low-salience target letter “T” inserted. Fourth row: scene regions for low- and high-salience targets as determined with the T.E.A. (low salience: upper squares with blue border, high salience: lower squares with red border); from left to right: scene region without target letter, with small letter inserted, with large letter inserted.

**Comment:** One important reason for developing the T.E.A. was that we wanted to generate within-scene manipulations of target salience and target size. When manipulating target size, targets of different sizes were placed at the same location within a given scene (Clayden et al., 2020). When manipulating target salience, however, the targets of varying salience will necessarily be placed at different locations within a given scene. In this case, it is important to ensure that the target’s mean distance from the center of the scene does not differ for, for example, low- and high-salience targets (Nuthmann et al., 2021).

**Closing comment:** While algorithmic target placement reduces the variability between scenes with regard to target salience, it does not eliminate it completely. Therefore, we recommend analyzing the data with linear mixed models, because it allows researchers to include scene items as a random factor (Clayden et al., 2020; Nuthmann et al., 2021). 

# References

Clayden, A. C., Fisher, R. B., & Nuthmann, A. (2020). On the relative (un)importance of foveal vision during letter search in naturalistic scenes. _Vision Research, 177,_ 41-55. https://doi.org/10.1016/j.visres.2020.07.005

Nuthmann, A., Clayden, A. C., & Fisher, R. B. (2021). The effect of target salience and size in visual search within naturalistic scenes under degraded vision. _Journal of Vision, 21_(4), 1-26. https://doi.org/10.1167/jov.21.4.2

**Date of documentation: July 2020, extended April 2021, author: Antje Nuthmann**