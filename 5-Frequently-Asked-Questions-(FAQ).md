1. __There are data missing in the FinalReport sheet, why?__
Chronus does not calculate the concentrations of U and Th, and the ratios and uncertainties for Tera Wasseburg. However, we are using the report template from PlasmAge initiative (http://www.plasmage.org/recommendations).

2. __Should I use the GJ1 - Lab Crystal or the GJ1 - Jackson 2004?__
The first data is the result of analyses conducted in the GJ1 crystal analyzed at the Geochronology Laboratory of the University of Brasília (UnB). On the other hand, GJ1 - Jackson 2004 is the data for GJ1 as indicated by Jackson et al, 2004. Check the description of these data in the _Options -> External Standard_ menu.

3. __About the cycles of each sample, should I run the **standard deviation test** before or after checking each sample?__
As a suggestion, running this test before checking each sample is better because the outliers tend to be removed automatically. If you run it after manually removing cycles, the effect can be an unnecessary removal of data. 

4. __Which papers should I read to understand U-Pb and Chronus?__
_About U-Pb, It's hard to say, there a lot of good papers describing the method, but I will suggest a list:_

	1. **Bühn, B. et al. High spatial resolution analysis of Pb and U isotopes for geochronology by LA-ICP-MS. 2009**
	1. **Schoene B, 2013, U-Th-Pb Geochronology, In Holland, H.D. and Turekian, K.K., Treatise on Geochemistry 2nd edition, vol. 4,  p 341-378. Oxford Elsevier**

	1. Albarede. Precise and accurate isotopic measurements using multiple-collector ICPMS
	1. Andersen, T. Correction of common lead in U-Pb analyses that do not report 204Pb. 2002 
	1. Hanchar _ Hoskin. Zircon. Reviews in mineralogy and geochemistry. Volume 53, 2003
	1. Hortswood, M. S. A.  Common-Pb corrected in situ U–Pb accessory mineral geochronology by LA-MC-ICP-MS. 2003
	1. Kosler, J. et al. U-Pb dating of detrital zircons for sediment provenance studies - ICPMS vs SIMS. 2002
	1. Ludwig, K. R. Isoplot 3.75-4.15 manual. 2012
	1. Vermeesch and Garzanti. An R package for statistical provenance analysis. 2016
	1. Vermeesch and Garzanti. Making geological sense of Big Data in sedimentary provenance analysis. 2015
	1. Vermeesch, P. How many grains are needed for a provenance study. 2004
	1. Vermeesch, P. How to use the Provenance package
	1. Vermeesch, P. Multi-sample comparison of detrital age distributions. 2013
	1. Vermeesch, P. On the visualization of detrital age distributions. 2012
	1. Vermeesch, P. Provenance package documentation (R language). 2016
	1. Wiedenbeck, M. Allè, P. Three natural zircon standards for U-Th-Pb, Lu-Hf trace element and REE analyses. 1995
	1.  Jackson, S. E. et al. The application of laser ablation-inductively coupled plasma-mass spectrometry to in situ U–Pb zircon geochronology. 2004

_Chronus was developed during my master and there are some abstracts describing it or the related topics. There is also my master's dissertation. Check the list below._
	
* Oliveira et al. PAD zircon. SSAGI, 2014
* Oliveira F. V. et al. Automation of LA-MC-ICPMS U-Pb data entry in in-house Excel spreadsheet using Visual Basic for Application (VBA). SSAGI, 2014
* Oliveira. Chronus - Um novo suplemento para a  redução de dados U-Pb obtidos por LA- MC-ICPMS. Universidade de Brasília. 2015

## About the data reduction (not exactly Chronus)
1. __What are the criteria to accept or reject data after calculating with Chronus?__
As we standard, we reject samples with: 
	* 7/5 (1 sigma) uncertainties > 5%
	* Rho < 0.5
	* 206*(%) > 3 % (common Pb estimated with the Stacey & Kramers, 1975, model)

**You can use the *Filter Data* tool, available in Chronus toolbar, to accomplish this task.**

**These criteria is not an official standard, each laboratory adopt different criteria, so you can set it as you want.** 

* When we want to evaluate the distribution of the ages (e.g. using the probability density diagram), we also apply filters of discordance:
	* For grains with 68 ages > 1 Ga, 68 / 76 must be >= -10 and <= 10
	* For grains with 68 ages < 1 Ga, 68 / 76 must be >= -10 and <= 10

**Discordance calculated as (1-(68 age / 76 age)) X 100**


**Send your questions using the issues tool (https://github.com/Felipe-UnB/Chronus/issues). You might help someone else who also has the same question.**