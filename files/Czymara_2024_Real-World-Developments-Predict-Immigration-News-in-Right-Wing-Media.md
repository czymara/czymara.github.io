# Real-World Developments Predict Immigration News in Right-Wing Media: Evidence from Germany

Czymara, C. S. (2024). *Mass Communication and Society*.

- Published version: https://doi.org/10.1080/15205436.2023.2240307
- PDF: https://czymara.com/files/Czymara_2024_Real%20World%20Developments%20Predict%20Immigration%20News%20in%20Right%20Wing%20Media.pdf

> This is a plain-text version of the PDF for search engines and AI tools. Text, tables and figures were extracted automatically and may contain errors. Please read and cite the published version.

---

**Mass Communication and Society** 

<!-- Start of picture text -->
R Routledge<br><!-- End of picture text -->

**[ISSN: (Print) (Online) Journal homepage: https://www.tandfonline.com/loi/hmcs20](https://www.tandfonline.com/loi/hmcs20)** 

# **Real-World Developments Predict Immigration News in Right-Wing Media: Evidence from Germany** 

## **Christian S. Czymara** 

**To cite this article:** Christian S. Czymara (2024) Real-World Developments Predict Immigration News in Right-Wing Media: Evidence from Germany, Mass Communication and Society, 27:1, [50-74, DOI: 10.1080/15205436.2023.2240307](https://www.tandfonline.com/action/showCitFormats?doi=10.1080/15205436.2023.2240307) 

**To link to this article:** <u>https://doi.org/10.1080/15205436.2023.2240307</u> 

<!-- Start of picture text -->
© 2023 The Author(s). Published with View supplementary material<br>6) license by Taylor & Francis Group, LLC. + a<br>9 Published online: 31 Aug 2023. e Submit your article to this journal  2<br>Article views: 555 View related articles<br>Lull IQ] a<br>View Crossmark data Citing articles: 1 View citing articles<br>This article has been awarded the Centre<br>So for Open Science 'Open Materials' badge.<br><!-- End of picture text -->

Full Terms & Conditions of access and use can be found at https://www.tandfonline.com/action/journalInformation?journalCode=hmcs20 

MASS COMMUNICATION AND SOCIETY 2024, VOL. 27, NO. 1, 50–74 https://doi.org/10.1080/15205436.2023.2240307 

**Real-World Developments Predict Immigration News in Right-Wing Media: Evidence from Germany** Christian S. Czymara a,b 

aDepartment of Sociology and Anthropology, Tel Aviv University, Tel Aviv, Israel; bDepartment of Sociology with Focus on Quantitative Methods for Social Research, Goethe University Frankfurt, Frankfurt am Main, Germany 

##### **ABSTRACT** 

Exclusionist positions on immigration have become a key component of right-wing ideology in most countries around the world. Combining group threat and news values theory, this study sheds light on the emergence of right-wing discourses on immigration based on one of Germany’s most influential rightwing print outlets. I employ supervised and unsupervised machine-learning methods on almost 54,000 articles published between 1998 and 2019 to test whether real-world conditions shape immigration news. Results show that reporting on immigration generally increased over time and peaked during the refugee inflow in 2015/16. Immigration numbers, foreigner crime rates, and Jihadist terror attacks predict the salience of the immigration issue in the overall news as well as discursive shifts within immigration news. During times of high immigration, articles were more likely to address topics related to deportation and closing borders or the criminalization of immigration. Terrorism was more present in immigration news after attacks, especially after attacks in Germany. Foreigner crime did not significantly increase reporting on crime in immigration news. In short, right-wing immigration discourses seem responsive to real-world developments and events that enable exclusionary rhetoric and a threatening portrayal of immigrants. 

**CONTACT** Christian S. Czymara christian@czymara.com @cczymara Department of Sociology and Anthropology, Tel Aviv University, Tel Aviv, Israel Supplemental data for this article can be accessed online at [https://doi.org/10.1080/15205436.](https://doi.org/10.1080/15205436.2023.2240307) [2023.2240307](https://doi.org/10.1080/15205436.2023.2240307) 

> © 2023 The Author(s). Published with license by Taylor & Francis Group, LLC. 

> This is an Open Access article distributed under the terms of the Creative Commons Attribution License (http:// creativecommons.org/licenses/by/4.0/), which permits unrestricted use, distribution, and reproduction in any medium, provided the original work is properly cited. The terms on which this article has been published allow the posting of the Accepted Manuscript in a repository by the author(s) or with their consent. 

MASS COMMUNICATION AND SOCIETY 51 

### **Introduction** 

In recent years, right-wing alternative media have mushroomed in many countries around the globe, challenging “classical” mainstream media as the main source of information for a growing number of people (Atton, 2015; Holt et al., 2019; Rone, 2021). A key component of these outlets is their criticism of generous immigration politics and the seemingly too-liberal reporting on immigration by mainstream media (Klawier et al., 2022). Although the internet contributed to the proliferation of these alternative media, their existence predates the web (Atton, 2015). Holt (2016) coined the term “immigration-critical alternative media” for such outlets, defined by their immigration-critical perspective and accusations of mainstream media as being biased against such a perspective (also see Nygaard, 2019). Since media reporting on immigration can influence attitudes (Meeusen & Jacobs, 2017; Meltzer et al., 2020) and voting (Boomgaarden & Vliegenthart, 2007), the increasing success of right-wing alternative media calls for a systematic, large-scale analysis of the real-world drivers of immigration news in such outlets. 

This paper analyzes the relationships between real-world indicators and immigration news in one of Germany’s most popular right-wing outlets, _Junge Freiheit_ (JF). I first use validated supervised machine learning to predict articles on immigration based on all articles published between 1998 and 2019. Based on these almost 54,000 articles, I test whether potentially threatening developments, i.e., actual immigration, Jihadist terror attacks, and foreigner crime, predict the salience of immigration in the news overall. Subsequently, I employ unsupervised topic modeling to decompose immigration news into its thematic subcomponents and examine whether these real-world indicators explain discursive shifts within immigration news. 

#### **_The political right and immigration_** 

In public debates, the political right has become almost perfectly aligned with a more exclusionary stance on immigration. On the level of voters, the predictive power of left/right self-identification regarding anti-immigrant attitudes has increased over time (Abou-Chadi et al., 2021; de Vries et al., 2013). On the level of political parties, the presence of far-right parties has led to a legitimization of such views in national parliaments (Valentim, 2021), to the politicization of the immigration issue (Hutter & Kriesi, 2021), and has increased its salience (Gessler & Hunger, 2021). Both levels are also connected, as indicated by the association between political elite discourses on immigration and public opinion on the matter (Bohman, 2011; Schmidt-Catran & Czymara, 2022). 

At the same time, immigration plays an increasingly important role in mass media (Eberl et al., 2018). Newspapers often link immigration 

52 C. S. CZYMARA 

to negative aspects such as crime (Harris & Gruenewald, 2019) or describe immigration in terms of naturalized metaphors such as floods (El Refaie, 2001; Gabrielatos & Baker, 2008). A particularly immigration-hostile position is taken by right-wing alternative media (Holt, 2016; Nygaard, 2019), which became increasingly popular in recent years (Figenschou & Ihlebæk, 2019; Müller & Freudenthaler, 2022). These outlets are dependent on mainstream media to generate their content and “create an appearance of objectivity” (Nygaard, 2019, p. 13). Existing studies on right-wing alternative media have analyzed how they report the news (Müller & Freudenthaler, 2022; Nygaard, 2019), their relationship to mainstream media (Figenschou & Ihlebæk, 2019; Holt et al., 2019; von Nordheim et al., 2019), or how they organize political mobilization (Rone, 2021). The present paper adds to this literature by exploring the drivers of right-wing immigration news over more than two decades. 

#### **_Explaining right-wing alternative media reporting on immigration_** 

Due to practical limits, journalists and editors must make selection decisions when evaluating what should be covered in the news. By reporting some aspects and neglecting others, newsmakers can create a reality that might not correspond to actual conditions (Lippmann, 1921). Which news gets selected depends on its estimated value and commercial aspects. According to _news value theory_ , elements such as negativity and proximity influence an event’s newsworthiness (Jacobs et al., 2018; Vliegenthart & Boomgaarden, 2007). Events of negative nature or those that happen closer to oneself are, ceteris paribus, expected to attract more journalistic attention than neutral or positive events or events happening further away (Altheide, 1976, 2002). 

While news value theory has been developed in the context of mainstream media, it is reasonable to assume that the value of news is also relevant for editors’ selection of content in right-wing alternative media. However, what makes events newsworthy might differ to some degree between mainstream and right-wing alternative media. This is because of the ideological differences between the two, especially regarding the immigration topic, where the far-right is more negative than mainstream media. According to _group threat theory_ , exclusionary positions rise the more immigrants are viewed as threatening the majority population (Blumer, 1958; Quillian, 1995). Their anti-immigration position leads to the assumption that right-wing alternative media consider _threat_ as a news value. Thus, right-wing alternative media should be particularly likely to respond to developments that have a threatening character, as such threatening developments should be considered newsworthy. 

MASS COMMUNICATION AND SOCIETY 53 

Group threat theory also helps explain which developments are deemed threatening: Those that increase economic competition, trigger fights over norms and values, challenge a country’s ethnic homogeneity (Quillian, 1995; Semyonov et al., 2006), or pose a risk to personal or national security (Kovář, 2019). Mainstream media reporting on immigration often corresponds to such themes as it includes the cultural or economic consequences of immigration (Czymara & van Klingeren, 2021; Greussing & Boomgaarden, 2017; Kovář, 2022) and tends to connect immigration to security (Kovář, 2019), crime (Harris & Gruenewald, 2019), and terrorism (Galantino, 2020). Accordingly, mass media reporting correlates with more negative attitudes toward immigration (Czymara & Dochow, 2018; Meltzer et al., 2020; Schlueter & Davidov, 2013), as people are more hostile toward minority groups that are depicted negatively in the news (Meeusen & Jacobs, 2017). 

In line with the assumption that threat plays a particularly strong role for right-wing alternative media, Nygaard (2019) qualitatively shows that Scandinavian right-wing alternative media often describe immigration as a “serious threat against the societal peace and order” (Nygaard, 2019, p. 13) and von Nordheim et al. (2019) demonstrate quantitatively that content related to economic and cultural threats that refugees allegedly pose to German society made up a significant share of immigration news in the _Junge Freiheit_ in 2015/16. In the following, I will discuss how threatrelated content is connected to real-world developments. 

#### **_Real-world developments as drivers of immigration news_** 

The topics typically associated with immigration threat, i.e., demographic replacement, crime, terrorism, or economic competition, appear to be rooted in real-world conditions. As argued above, a threatening character should increase news value particularly for right-wing alternative media given their anti-immigration position. While, for example, the negative nature of terror attacks makes them newsworthy for mainstream media according to news values theory, Islamist attacks are particularly relevant for right-wing immigration news because it fits their ideology. I analyze three real-world indicators that are relevant according to group threat theory: actual immigration, crime, and terrorism. 

#### **_Immigration_** 

Immigrant group size is perhaps the most used indicator in research testing group threat theory (see Pottie-Sherman & Wilkes, 2017 for a meta-analysis on its correlation with immigration attitudes). If society is perceived as a zero-sum game, which is an argument regularly found among the farright, more immigrants imply fewer economic or cultural resources for 

54 C. S. CZYMARA 

natives. Put differently, immigration poses a threat to the majority, which, in turn, increases its news value. 

Research on mainstream media in Europe indicates that migrant inflows were addressed in the media during the so-called Migration Crisis (Beckers & Van Aelst, 2019; Gottlob & Boomgaarden, 2020; Greussing & Boomgaarden, 2017), but had limited impact on reporting before 2015 (Jacobs et al., 2018; Lawlor, 2015; Lubbers et al., 1998; Vliegenthart & Boomgaarden, 2007). The influence of immigration numbers on news should be even more pronounced in right-wing alternative media due to their anti-immigration bias (Nygaard, 2019). Hence, I formulate the following hypothesis: 

**H1a:** High immigration numbers are associated with more articles on immigration in right-wing alternative media. (Immigration-SalienceHypothesis) 

Immigration numbers might not only increase the salience of the immigration issue in the news overall but also shape the content within immigration news. Content analyses show that right-wing alternative media tend to report immigration as threatening (Nygaard, 2019; von Nordheim et al., 2019). As this is more plausible during times of high inflow, I test whether actual immigration increases the presence of topics relating to cultural, economic, or security-related threats: 

**H1b:** Rising immigration rates increase threat-related topics within immigration news in right-wing alternative media. (Immigration-TopicsHypothesis) 

#### **_Crime_** 

Crime is a recurring topic in media reporting on immigration. News about crime often describes ethnic minority perpetrators as more crime-prone and threatening (Harris & Gruenewald, 2019; Jacobs, 2017) and the focus on crime is even stronger for conservative newspapers (Lubbers et al., 1998). Research from the US suggests that racialized reporting on crime is associated with more concerns and a higher perception of Black people as violent (Dixon, 2008). Concerns about crime also correlate with negative views on immigration in Germany (Fitzgerald et al., 2012). Jacobs et al. (2018) report no effect of crime rates on crime reporting in immigration news in mainstream media. However, Jacobs et al. (2018) use total criminal offenses recorded by the police and do not further differentiate between types of perpetrators. While all crime is negative, crime with foreign 

MASS COMMUNICATION AND SOCIETY 55 

suspects can most clearly be connected to immigration.<sup>1</sup> This, in turn, increases its value, particularly for immigration-critical right-wing alternative media. Thus, I expect that: 

**H2a:** Rising foreigner crime rates are associated with more articles on immigration in right-wing alternative media. (Crime-Salience-Hypothesis) 

**H2b:** Rising foreigner crime rates increase the crime topic within immigration news in right-wing alternative media. (Crime-Topic-Hypothesis) 

#### **_Terrorism_** 

Several terrorist attacks conducted in the name of political Islam have hit Europe, including Germany, in recent years (see Helbling & Meierrieks, 2020). The media sometimes connects these attacks to immigration (Galantino, 2020), with public speakers of the right being particularly likely to connect immigration and terrorism. For example, Hungarian Prime Minister Viktor Orbán stated in 2015 that “all the terrorists are basically migrants” (Kaminski, 2015). Chan et al. (2020) show that news about refugees was more related to fear when connected to terrorism. Jacobs et al. (2018) point to a positive but small effect of terrorism on the salience of terrorism in migration news in mainstream media. One reason for small effects is that undifferentiated measures of terrorism lump together very different attacks. Mixing different attacks is especially problematic when analyzing right-wing media because the effects of right-wing and Islamist terrorism can cancel each other out (cf. Jacobs & van Spanje, 2021). As Islamist attacks can most clearly be connected to immigration, the value of such attacks should be high for right-wing alternative media, as they have an anti-immigration disposition. Therefore, I expect: 

**H3a:** Islamist attacks are associated with more articles on immigration in right-wing alternative media. (Terror-Salience-Hypothesis) 

**H3b:** Islamist attacks increase the terrorism topic within immigration news in right-wing alternative media. (Terrorism-Topic-Hypothesis) 

Another aspect that increases the value of news is the proximity of an event (Altheide, 1976; Vliegenthart & Boomgaarden, 2007). This implies that 

> 1Foreigners are not identical to immigrants, as the former are defined by citizenship and the latter by migration status. However, this conceptual difference usually plays a minor role in public perceptions. Similarly, refugees are not identical to immigrants and Europeans tend to view refugees more positively than immigrants (De Coninck, 2020), even though this was not always the case (Abdelaaty & Steele, 2022). 

56 C. S. CZYMARA 

terrorist attacks that happen in the home country are particularly newsworthy, which is the final hypothesis: 

**H3c:** Domestic attacks have a greater impact than international attacks. (Domestic Attacks-Hypothesis) 

#### **_Case selection_** 

#### **_A brief history of immigration in postwar Germany_** 

Immigration to West Germany after the Second World War rose in the 1960s when the Federal Republic of Germany signed a contract with Turkey to receive so-called _Gastarbeiter_ (“guest workers”), which would fill temporary labor shortages but ultimately lead to long-term immigration (Ellermann, 2015). Until the 1990s, Germany’s national identity was rather exclusionary even though the country became increasingly diverse (Kurthen, 1995). In the investigated period of this study, immigration peaked in late 2015, when Germany received five times as many asylum applications as any other EU country (Burmann & Valeyatheepillay, 2017). During this time, media influence on concerns about immigration was especially strong (Vestergaard, 2020). Rage against Germany’s handling of the refugee inflows among the far-right further intensified after refugees were connected to the sexual assaults in Germany on New Year’s Eve in 2015/16 (Czymara & Schmidt-Catran, 2017, p. 737 f.; Schwemmer, 2021), which caused a rise in anti-refugee violence (Frey, 2020; Jäckle & König, 2018). After 2016, immigration to Germany ebbed again. Nevertheless, the Alternative für Deutschland ( _AfD_ ), a right-wing party advocating for stricter immigration laws, became the third largest party in the 2017 federal election and has remained in the parliament since (Arzheimer, 2015; Mushaben, 2020). 

#### **The** **_Junge Freiheit_** 

Established in 1986, the _Junge Freiheit_ (JF) is Germany’s largest right-wing print outlet. With a circulation of over 30,000 sold copies each quarter (IVW, 2021), JF is the fifth-largest weekly newspaper in Germany. In fact, it is one of the very few examples of print media for which circulation numbers are increasing. Between 2008 and 2019, the circulation of paid copies almost doubled, rising from roughly 16,600 to over 31,000, as Figure 1 shows. At the height of the so-called Migration Crisis, the JF sold more than 43,500 copies. 

Ideologically, the JF is located between the conservative and the far-right, often bridging democratic conservatism and the radical right (Braun et al., 

<!-- Start of picture text -->
40000<br>35000<br>5<br>2<br>$ 20000:<br>£<br>5<br>25000<br>20000<br>2008-1 2010-1 2012-1 206-1 2016-1 2018-1 2020-1<br>Quarter<br><!-- End of picture text -->

![Figure 1](figures/Czymara_2024_Real-World-Developments-Predict-Immigration-News-in-Right-Wing-Media/figure-1.png)

**Figure 1.** Circulation of _Junge Freiheit_ over time. Source: IVW (Data only available from 2008 onward) 

2007; Czymara & Bauer, 2023). It has been described as “one of the sharpest weapons in the arsenal of the New Right” in Germany (Braun et al., 2007, p. 17).<sup>2</sup> The JF often refers to itself as challenging the leftist mainstream in politics and media, which is reflected in its slogan “Wochenzeitung für Debatte” (“Weekly for Debate”). Albeit officially unaffiliated, the JF also has a strong connection with the AfD. _The Economist_ described the relationship between JF and AfD as overlapping “much as Fox News does with America’s Republicans” (The Economist, 2016). Its outreach, ideological position, and political influence make the JF a relevant case for studying right-wing news on immigration. 

> 2All translations by the author. 

58 C. S. CZYMARA 

### **Data & method** 

#### **_Identifying immigration news_** 

I draw upon web-scraped data from the online archive of _Junge Freiheit_ , which provides all articles published in its print edition from 1997 to the present. For the period between 1998 and 2018, for which data on the covariates were available, this resulted in almost 54,000 unique articles in total. To identify articles about immigration, I first used regular expressions to select articles that mention at least one keyword.<sup>3</sup> Manually evaluating this sample revealed that some articles were unrelated to immigration. To tackle this, I drew a random sample of 600 articles, which were manually coded by a student assistant. In the next step, I trained a Naive Bayes classifier using Benoit et al. (2021) to detect articles about immigration in the overall dataset. Using an unseen part of the hand-coded data for validation shows that the machine caught almost all relevant articles in the validation data (recall: 0.97) while selecting primarily relevant articles only (precision: 0.78).<sup>4</sup> Employing the trained model on the test data resulted in 5,695 positive predictions. Thus, about 10.6% of articles were predicted to be immigration news. 

#### **_Real-world indicators_** 

_Immigration_ is measured by the number of immigrants to Germany with non-EU citizenship (Eurostat’s table _migr_imm1ctz_ ). Further disaggregating citizenship by country, unfortunately, is not possible, because such data is not available for the period before 2008. 

To measure _Crime_ , I draw upon the Police Crime Statistics of Germany provided by the Federal Criminal Police Office (BKA, 2021). I use the share of reported crimes committed by non-German suspects because this statistic is particularly relevant for immigration-related group threat. More detailed information on the nature or the severity of foreigner crime is unfortunately not available. 

For _Terrorism_ , I draw upon data from the Fondation pour l’innovation politique (Fondapol), which collects information on Islamist attacks throughout the world (see Fondapol, 2021: 10f. for their definitions of terrorism and Islamism). To select the most relevant events, I focus on attacks that had at least one casualty and happened in either Western 

> 3The regular expression is _”migran*t|fl(u|ü)cht|asyl|(ein|zu)wander|ausländer|integration| aufenthaltsgenehmigung|einbürgerung.”_ 

> 4These scores are similar but somewhat exceed von Nordheim et al. (2019), who use a search string-based approach to identify articles on the Migration Crisis in the JF. Alternatively, I also trained a support vector machine, which performed a little better regarding precision (0.82) but worse regarding recall (0.84). 

**Table 1.** Descriptive statistics <u>(</u> _n_ = 53,818). 

||Mean|Std. dev.|Min|Max|
|---|---|---|---|---|
|**Outcome**|||||
|p(Immigration article)|0.106|0.308|0|1|
|**Explanatory variables**|||||
|Immigration numbers|0.231|0.214|0|1|
|Foreigner crime rate|0.315|0.315|0|1|
|Terror attacks (West)|0.07|0.255|0|1|
|Terror attacks (Germany)|0.004|0.065|0|1|

Europe or the US. Given the weekly nature of the JF publications, I created a binary variable with the value 1 for the two weeks following at least one attack and 0 if no attack happened in the two weeks before. To test H3c, I also generated a version of this variable that captures only attacks in Germany. 

For the regression models, I rescaled immigration and crime rates to range from 0 to 1 to ensure the comparability of coefficients. Table 1 shows descrip- [tive statistics of all variables and Figure A1 in the supplemental materials plots](https://doi.org/10.1080/15205436.2023.2240307) the correlations between these variables. 

#### **_Method_** 

To test the influence of real-world indicators on the overall _salience_ of immigration in the news, I run a set of models that regress the binary outcome (1: article is about immigration vs. 0: article is not about immigration) on each real-world indicator based on the whole corpus ( _N_ = 53,818 articles). To account for the potential clustering of articles published in the same issue, I employ hierarchical linear probability models that estimate a random intercept on the issue (i.e.: week) level using Bates et al. (2015). All models control a yearly trend. The results are stable to other modeling choices, as I report in more detail below. 

For my second aim, I analyze whether real-world indicators change the _composition_ of immigration news. To answer this question, I draw upon the subset of articles that are about immigration, i.e. the ones with the value 1 in the outcome of the previous analysis ( _N_ = 5,695). To decompose immigration news into its thematic subcomponents, I use Structural Topic Modelling (STM) (Roberts et al., 2019), an unsupervised machine-learning method that identifies word clusters that often represent latent themes ( _topics_ ). STM yields, first, the probability for each term in each topic and, second, the probability of each topic in each article. Each topic consists of all terms, terms, with varying probabilities, and each article consists of all topics, topics, with varying probabilities. I run models that estimate 30 topics in total. Appendix A documents this decision. After identifying relevant topics, I run a set of models that regress the probability 

60 C. S. CZYMARA 

of each topic on each real-world indicator (see the estimateEffect() function of Roberts et al. (2019) for more details). 

### **Results** 

#### **_Descriptive overview_** 

Plotting articles over time in Figure 2 (black line) shows that immigrationrelated content has increased in the past 20 years. In 1998, the first year of the analyzed period, the average number of weekly articles on immigration issues was merely 2.37. During the peak of the refugee debate in 2016, this number increased more than sixfold to 15.1. After 2016, there is a downward tendency, but attention remains at significantly higher levels 

<!-- Start of picture text -->
60:<br>o<br>— Articles on<br>immigration<br>_—— ForeignerfinImmigration(in 100percent)crime<br>20:<br>0<br>2000 2005 2010 2015 ‘2020<br><!-- End of picture text -->

![Figure 2](figures/Czymara_2024_Real-World-Developments-Predict-Immigration-News-in-Right-Wing-Media/figure-2.png)

**Figure 2.** Development of immigration news in _Junge Freiheit_ , actual immigration numbers, foreigner crime rates, and terror attacks. LOESS for rescaled variables for readability. Grey vertical lines are Jihadist attacks in Western countries, black vertical lines are attacks in Germany. 

MASS COMMUNICATION AND SOCIETY 61 

compared with the period before 2015. In 2019, there were still roughly 10 articles on immigration in an average week, while the overall output of the JF remained largely stable. 

The importance of immigration in right-wing media has increased over time, which mirrors prior research on far-right parties (Abou-Chadi et al., 2021) and voters (de Vries et al., 2013). The Migration Crisis seems to have worked as a catalyst in this respect. Figure 2 reveals that real-world immigration (blue line) and foreigner crime (red line) seem to follow similar trends. To test these relationships more thoroughly, I turn to the regression models. 

#### **_The relationship between issue salience and real-world indicators_** 

All four predictors are positively associated with the overall issue salience of immigration ( _p <_ .01 in all cases). Figure 3 shows the coefficients of the four hierarchical linear probability models (full models shown in Table A1 in the 

<!-- Start of picture text -->
Immigration rate —_——<br>Foreigner crime rate: ———<br>Terror attack —_——<br>Terror attack (DE) —<br>060 obs O70 o1 on0<br><!-- End of picture text -->

![Figure 3](figures/Czymara_2024_Real-World-Developments-Predict-Immigration-News-in-Right-Wing-Media/figure-3.png)

**Figure 3.** Predictors of immigration news. 

62 C. S. CZYMARA 

appendix). All effect sizes are comparable as the continuous variables were standardized. The relationship is strongest for the foreigner crime rate, where moving from the minimum value to the maximum implies a 15% point increase in the probability that an article is about immigration, 95% CI [.14, .17]. With an estimated effect of 13 percentage points, the effect is similar in size but slightly weaker for immigration rates, 95% CI [.11, .14]. These associations are sizable and resemble roughly half a standard deviation of the outcome _(SD_ = 0.31).<sup>5</sup> 

Articles that are published two weeks after an Islamist terror attack in the West have a four points higher probability of addressing immigration compared to those that are not published after an attack. While this effect is statistically significant, it is not very large. In comparison, the effect doubles when such an attack happened in Germany. Due to the limited number of attacks, however, the effect of attacks in Germany is estimated with high statistical uncertainty, 95% CI [.02, .14]. 

H1a, H2a, and H3a stated that actual immigration numbers, foreigner crime, and terror attacks, respectively, predict higher salience of immigration in the news. The results support these expectations. The correlations are substantial and, interestingly, immigration and foreigner crime rates outperform terror attacks in these models. H3c argued that domestic attacks have a greater impact than international ones. The data also confirms this, as the estimated effect for domestic attacks is roughly twice as strong as the effect for attacks in the West in general. A likelihood ratio test confirms the statistical difference between both models at _p_ < .0001. 

These results are stable to numerous modeling choices. In the [supplemental materials, I present hierarchical logistic instead of linear](https://doi.org/10.1080/15205436.2023.2240307) probability models (Table A2), models that allow the effect of the respective predictor to vary across issues (i.e. include a random slope) (Table A3), models without a time trend (Table A4), models that control for the exceptional years 2015/16 (Table A5), or that drop 2015/16 altogether (Table A6). All conclusions above hold. 

#### **_Discursive shifts in immigration news and real-world indicators_** 

After establishing that the real-world indicators correlate with overall issue salience, I turn to the topic models to examine whether they also influence the composition of articles within the immigration discourse. I coded the topics based on their most probable terms as well as articles. Table 2 shows 

> 5These estimates are based on separate models for each predictor since my interest lies in the total relationship between each predictor and issue salience and one should generally refrain from substantively interpreting multiple coefficients of the same model (cf. Westreich & Greenland, 2013). 

|||Economy|billion<br>money<br>company<br>cost<br>bank<br>tax<br>private|he appendix).|
|---|---|---|---|---|
|<br>Demography|population<br>share<br>demographer<br>statistician<br>studies<br>immigration<br>development|_Economic topics_<br>Welfare state|Hartz (Germany’s social system)<br>iv<br>unemployed<br>benefit<br>claim<br>roma<br>social assistance|German original, see Table A7 in t|
|<br>Illegal immigration|illegal<br>african<br>migrant<br>africa<br>ship<br>mediterranean<br>itali|_ral topics_<br>National identity|people<br>culture<br>cultural<br>identity<br>concept<br>nation<br>history|re not duplicates in the|
|_gration topics_<br>Asylum|asylum applicant<br>deportation<br>authorities<br>asylum<br>condition<br>rejected<br>month|_Cultu_<br>Islam|islam<br>muslim<br>religion<br>moslem<br>religios<br>christ<br>christian|terms (duplicates a|
|_Immi_<br>Integration/citizenship|integration<br>objection<br>state citizenship<br>immigration<br>citizenship<br>immigration<br>immigration|<br>Ethnic violence|youth<br>school<br>violence<br>migration background<br>game<br>racism<br>arab|s of the stemmed German|
|German immigrationpolicy<br>EU immigrationpolicy|immigration<br>migration<br>migrant<br>international<br>asylum<br>migrant<br>illegal<br>global<br>welcome culture<br>pact<br>mass immigration<br>un<br>uncontrolled<br>destination|_Security topics_<br>Terrorism<br>Crime|islamist<br>police<br>attack<br>offense<br>terrorist<br>victim<br>terror<br>policeman<br>attack<br>crime<br>afghanistan<br>officer<br>authorities<br>man|_Note_: The table shows the most likely English translation|

64 C. S. CZYMARA 

the relevant topics and their most probable terms. Six topics directly relate to immigration ( _German immigration policy, EU immigration policy, Integration/citizenship, Asylum, Illegal immigration, Demography_ ), two correspond to cultural ( _Religion, National identity_ ), and two to economic ( _Economy, Welfare state_ ) issues, and one is _Ethnic violence_ . Moreover, there is also one topic particularly addressing _Terrorism_ and a _Crime_ topic.<sup>6</sup> Figure 4 plots the coefficients of the models that regress the articles’ probabilities for each topic on actual immigration. The two topics most 

<!-- Start of picture text -->
Welfare state<br>Terrorism: —<br>National identity —_——<br>Islam: ——<br>Integrationcitzenship i ——<br>legal immigration —_——<br>German immigration policy ———<br>EU immigration policy<br>Ethnic violence ———<br>Economy<br>Demography —_——<br>Crime<br>Asylum —<br>01050 01025 (0.000 (0.025 (0.050 0.075<br><!-- End of picture text -->

![Figure 4](figures/Czymara_2024_Real-World-Developments-Predict-Immigration-News-in-Right-Wing-Media/figure-4.png)

**Figure 4.** Topic probabilities and immigration. 

> 6Note that not all 30 topics are theoretically relevant, including for example content related to certain countries. Finding irrelevant topics is common when applying topic modeling to journalistic texts (Jacobi et al., 2016, p. 11) and is to be expected, as news articles most often cover more than one topic (Grimmer & Stewart, 2013, p. 272). The full set of topics is available in Table A7 in the appendix. I refrain from labeling the other topics in Table A7 to avoid imposing structure on unclear topics. 

MASS COMMUNICATION AND SOCIETY 65 

strongly correlating with real-world immigration are _Asylum_ and _German immigration policy_ . Comparing times of lowest immigration with those of highest immigration roughly equals a 5.7-point increase in the probability that an article covers the _Asylum_ topic and a 4.6-point increase that it includes the _German immigration policy_ topic (both _p_ < .001). _Illegal immigration_ is weaker but still positively associated with immigration ( _p_ = .003). The other topics are either negligibly or negatively correlated with immigration. For example, the JF appeared to write less about culture ( _National identity_ , _Religion_ ), security ( _Crime_ , _Ethnic violence_ ), or economy ( _Economy_ , _Welfare state_ ) when immigration numbers are high. Note, however, that this is a relative decrease vis-à-vis all other content. Still, this implies that the JF did not react to immigration by turning to cultural, economic, or security topics, which are the classical domains in the group threat literature. H1b stated that right-wing media reporting includes more threatrelated topics when immigration is high. The evidence is somewhat ambiguous: On the one hand, topics related to cultural, economic, or security threats are not more present when immigration is high. On the other hand, immigration increases the salience of several topics that deal with deporting immigrants and closing borders. 

Do actual foreigner crime rates and terror attacks increase the prevalence of the _Crime_ respectively the _Terrorism_ topic within immigration news? I estimate three additional models to answer this question (analogous to the models of Figure 4): one regresses the _Crime_ topic on the crime rate, one regresses the _Terrorism_ topic on terror attacks in general, and one regresses the _Terrorism_ topic on terror attacks in Germany. The results are in Figure 5. 

Contrary to theoretical expectations, there is no evidence that crime reporting in immigration news is related to real-world crime developments. While the estimated effect is positive, it is not statistically significant ( _p_ = .104). H2b, that crime reporting in immigration news responds to foreigner crime rates, is thus refuted. 

Finally, reporting on terrorism is more present in immigration news after an attack. Figure 5 shows that attacks in Western countries lead to an increase in the _Terrorism_ topic by about 1.2 percentage points ( _p =_ .004). Moreover, attacks that happened in Germany increased the _Terrorism_ topic strongly by about 6.5 points ( _p_ < .001). The _Terrorism_ topic thus reacted more than five times stronger when an attack happened in Germany. However, this effect is again estimated with much statistical uncertainty due to the relatively low number of attacks, 95% CI [.03, .10]. H3b and H3c stated that terrorism is featured more in right-wing immigration news after an attack and that this is especially true for attacks in Germany. The results clearly show this: Islamist terrorism in the West generally increased media attention and attacks conducted in Germany had the strongest effect. 

66 C. S. CZYMARA 

<!-- Start of picture text -->
Teor (DE) on ee<br>cieea Tope<br>0.000 00 0680 0075 o00<br><!-- End of picture text -->

![Figure 5](figures/Czymara_2024_Real-World-Developments-Predict-Immigration-News-in-Right-Wing-Media/figure-5.png)

**Figure 5.** Crime and terrorism models. 

### **Conclusion** 

With the politicization of the immigration issue, the far-right has gained momentum in recent years (Hutter & Kriesi, 2021). Alternative media play a key role in shaping right-wing discourses (Figenschou & Ihlebæk, 2019; Holt et al., 2019; Rone, 2021). While existing research has focused on the way right-wing alternative media report immigration news (Müller & Freudenthaler, 2022; Nygaard, 2019), compared them to mainstream media (Figenschou & Ihlebæk, 2019; Holt et al., 2019; von Nordheim et al., 2019), and examined their mobilization strategies (Rone, 2021), the present paper extends this literature by looking at the patterns of immigration news and their relationship with real-world developments. Right-wing alternative media is most likely to report developments that are understood as threatening the ethnic majority (Quillian, 1995; Semyonov et al., 2006) because such media should see 

MASS COMMUNICATION AND SOCIETY 67 

these developments as particularly newsworthy (Altheide, 2002) due to its anti-immigration ideology (Nygaard, 2019; von Nordheim et al., 2019). 

Analyzing almost 54,000 articles published in Germany’s most popular alternative right-wing outlet _Junge Freiheit_ between 1998 and 2019 using supervised and unsupervised machine learning reveals several insights. Firstly, reporting on immigration has increased over time, peaking during the so-called Migration Crisis in late 2015 and 2016. Secondly, real-world immigration numbers, foreigner crime rates, and terror attacks all predict the salience of immigration in the overall corpus of articles. Thirdly, these real-world indicators correlate with discursive shifts within immigration news. During times of high immigration, topics related to deportation, closing borders, or the criminalization of the migration process increased the most. Articles were more likely to discuss terrorism after fatal Islamist attacks, especially if attacks happened in Germany. However, foreigner crime rates were not significantly related to the crime topic in immigration news. 

To some degree, these findings might come as a surprise, as it is sometimes argued that mainstream media reporting hardly follows real-world developments (Jacobs et al., 2018; Lawlor, 2015; Lubbers et al., 1998), but rather key events (Vliegenthart & Boomgaarden, 2007). Moreover, one could think that right-wing media would want to keep the immigration issue on the agenda no matter what, leading to ceiling effects. The present analysis suggests, however, that this is not the case: Right-wing alternative media reporting on immigration ebbs and flows with certain real-world events and developments, including immigration itself. Fearing that newcomers threaten the status quo of the majority population can be considered more plausible when actual immigration or foreigner crimes are high, or after Islamist terror attacks. Thus, the value of immigration news for right-wing alternative media is higher under these conditions, and the salience of the issue increases. Moreover, different sub-topics in immigration news respond to real-world developments and events, and thus the immigration discourse shifts when real-world conditions change. Topic models show that several exclusionary topics are more visible during times of high real-world immigration. 

These findings have implications for future research on real-world developments and media reporting on immigration. First, it appears that alternative media follow somewhat different logic compared to mainstream media due to its anti-immigration position that makes threat a news value. Prior research has argued that right-wing alternative media primarily responds to the mainstream press (Holt, 2016; Nygaard, 2019; von Nordheim et al., 2019). The present paper shows that right-wing alternative media also respond to the real world. Second, it seems crucial to use specific 

68 C. S. CZYMARA 

indicators of real-world developments, such as foreigner crime or Jihadist attacks, instead of broad and undifferentiated measures often used in prior research. Third, moving from mere issue salience to topic-specific shifts in news content leads to additional insights. Fortunately, rapidly developing computational methods will increasingly allow detailed analyses of large amounts of text. 

While the _Junge Freiheit_ is a relevant case to study, it is hard to assess how well it represents conservative or right-wing media in general or across different political contexts. Thus, the generalizability to other right-wing alternative media remains an open question. Future research could take a comparative perspective and analyze differences across countries with different histories or political systems. Analyzing news valence or stance could also be a promising endeavor. The most probable terms of many topics suggest a negative framing (e.g., illegal, violent, uncontrolled), but future research may want to quantify tone or emotion. Finally, the number of articles about immigration roughly resembles the trend in circulation, with both correlating with 0.65. However, whether addressing immigration topics _causes_ a rise in sales remains speculation due to the observational nature of this study. Future research might address this question using a natural experimental design. 

### **Acknowledgments** 

I presented this paper at the 72nd Annual International Communication Association Conference, the European Consortium for Sociological Research Annual Conference 2022, and the European Consortium for Political Research General Conference 2022. I thank all discussants there as well as Laura Jacobs for helpful comments and feedback on a previous version of the paper, Leo Bauer for writing the scraper, and Jannik Track for annotating the training data. 

### **Disclosure statement** 

No potential conflict of interest was reported by the author(s). 

### **Data availability statement** 

Data cannot be shared publicly because of Germany’s copyright law, which allows scraping of openly available data for scientific purposes but not sharing copyprotected material. Interested researchers can download the data from [https://jf-](https://jf-archiv.de/) [archiv.de/](https://jf-archiv.de/) using the following scraper: [https://github.com/leo-bauer/junge-freiheit-](https://github.com/leo-bauer/junge-freiheit-scraper) [scraper. The author had no special access privileges others would not have.](https://github.com/leo-bauer/junge-freiheit-scraper) 

MASS COMMUNICATION AND SOCIETY 69 

### **Open scholarship** 

This article has earned the Center for Open Science badge for Open Materials. The materials are openly accessible at https://doi.org/10.17605/OSF.IO/BWH78 

### **Notes on contributor** 

**_Christian S. Czymara_** is a postdoc at the Department of Sociology and Anthropology, Tel Aviv University, and the Department of Sociology with Focus on Quantitative Methods for Social Research, Goethe University Frankfurt. His research focuses on immigration, media, political communication, and public opinion and has been published in journals such as _Social Forces_ , _European Sociological Review, Journal of Ethnic and Migration Studies_ , and _Communications_ . 

### **ORCID** 

Christian S. Czymara http://orcid.org/0000-0002-9535-3559 

### **References** 

- Abdelaaty, L., & Steele, L. G. (2022). Explaining attitudes toward refugees and immigrants in Europe. _Political Studies_ , _70_ (1), 110–130. [https://doi.org/10.1177/](https://doi.org/10.1177/0032321720950217) [0032321720950217](https://doi.org/10.1177/0032321720950217) 

- Abou-Chadi, T., Cohen, D., & Wagner, M. (2021). The centre-right versus the radical right: The role of migration issues and economic grievances. _Journal of Ethnic and Migration Studies_ , _48_ [(2), 366–384. https://doi.org/10.1080/1369183X.](https://doi.org/10.1080/1369183X.2020.1853903) [2020.1853903](https://doi.org/10.1080/1369183X.2020.1853903) 

- Altheide, D. L. (1976). _Creating reality: How television news distorts events_ . Beverly Hills. 

- Altheide, D. L. (2002). _Creating fear: News and the construction of crisis_ . Transaction Publishers. 

- Arzheimer, K. (2015). The AfD: Finally a successful right-wing populist eurosceptic party for Germany? _West European Politics_ , _38_ (3), 535–556. [https://doi.org/10.](https://doi.org/10.1080/01402382.2015.1004230) [1080/01402382.2015.1004230](https://doi.org/10.1080/01402382.2015.1004230) 

- Atton, C. (2015). _The Routledge companion to alternative and community media_ . Routledge London. https://doi.org/10.4324/9781315717241 

- Bates, D., Mächler, M., Bolker, B., & Walker, S. (2015). Fitting linear mixed-effects models using {lme4}. _Journal of Statistical Software_ , _67_ (1), 1–48. [https://doi.org/](https://doi.org/10.18637/jss.v067.i01) [10.18637/jss.v067.i01](https://doi.org/10.18637/jss.v067.i01) 

- Beckers, K., & Van Aelst, P. (2019). Did the European migrant crisis change news coverage of immigration? A longitudinal analysis of immigration television news and the actors speaking in it. _Mass Communication and Society_ , _22_ (6), 733–755. https://doi.org/10.1080/15205436.2019.1663873 

- Benoit, K., Watanabe, K., Wang, H., Perry, P. O., Lauderdale, B., Gruber, J., & Lowe, W. (2021). _quanteda.textmodels: Scaling models and classifiers for textual data_ . https://CRAN.R-project.org/package=quanteda.textmodels 

70 C. S. CZYMARA 

- B K A . ( 2 0 2 1 ) . _P K S 2 0 2 0 — Z e i t r e i h e n_ . [h t t p s : / / w w w . b k a . d e / D E /](https://www.bka.de/DE/AktuelleInformationen/StatistikenLagebilder/PolizeilicheKriminalstatistik/PKS2020/PKSTabellen/Zeitreihen/zeitreihen_node.html) [AktuelleInformationen/StatistikenLagebilder/PolizeilicheKriminalstatistik/](https://www.bka.de/DE/AktuelleInformationen/StatistikenLagebilder/PolizeilicheKriminalstatistik/PKS2020/PKSTabellen/Zeitreihen/zeitreihen_node.html) [PKS2020/PKSTabellen/Zeitreihen/zeitreihen_node.html](https://www.bka.de/DE/AktuelleInformationen/StatistikenLagebilder/PolizeilicheKriminalstatistik/PKS2020/PKSTabellen/Zeitreihen/zeitreihen_node.html) 

- Blumer, H. (1958). Race prejudice as a sense of group position. _The Pacific Sociological Review_ , _1_ (1), 3–7. https://doi.org/10.2307/1388607 

- Bohman, A. (2011). Articulated antipathies: Political influence on anti-immigrant attitudes. _International Journal of Comparative Sociology_ , _52_ [(6), 457–477. https://](https://doi.org/10.1177/0020715211428182) [doi.org/10.1177/0020715211428182](https://doi.org/10.1177/0020715211428182) 

- Boomgaarden, H. G., & Vliegenthart, R. (2007). Explaining the rise of anti-immigrant parties: The role of news media content. _Electoral Studies_ , _26_ (2), 404–417. https://doi.org/10.1016/j.electstud.2006.10.018 

- Braun, S., Geisler, A., & Gerster, M. (2007). Die „Junge Freiheit “der „Neuen Rechten “. In _Die Wochenzeitung „Junge Freiheit “_ (pp. 15–41). Springer. https://doi.org/10.1007/978-3-531-90559-4_1 

- Burmann, M., & Valeyatheepillay, M. (2017). Asylum recognition rates in the top 5 EU Countries. _CESifo DICE Report_ , _15_ (2), 48–50. 

- Chan, C., Rinke, H., Wessler, E. M., Welbers, K., Atteveldt van, W., & Althaus, S. (2020). How combining terrorism, Muslim, and refugee topics drives emotional tone in online news: A six-country cross-cultural sentiment analysis. _International Journal of Communication: IJoC_ , _14_ (4), 285–305. [https://doi.org/](https://doi.org/10.1080/19312458.2020.1812555) [10.1080/19312458.2020.1812555](https://doi.org/10.1080/19312458.2020.1812555) 

- Czymara, C. S., & Bauer, L. (2023). Discursive Shifts in the German Right-Wing Newspaper Junge Freiheit 1997–2019: A Computational Approach. _German Politics_ , 1–28. https://doi.org/10.1080/09644008.2023.2231353 

- Czymara, C. S., & Dochow, S. (2018). Mass media and concerns about immigration in Germany in the 21st century: Individual-level evidence over 15 years. _European Sociological Review_ , _34_ (4), 381–401. https://doi.org/10.1093/esr/jcy019 

- Czymara, C. S., & Schmidt-Catran, A. W. (2017). Refugees unwelcome? Changes in the public acceptance of immigrants and refugees in Germany in the course of Europe’s ‘immigration crisis’. _European Sociological Review_ , _33_ (6), 735–751. https://doi.org/10.1093/esr/jcx071 

- Czymara, C. S., & van Klingeren, M. (2021). New perspective? Comparing frame occurrence in online and traditional news media reporting on Europe’s “Migration Crisis”. _Communications the European Journal of Communication Research_ , _47_ (1), 136–162. https://doi.org/10.1515/commun-2019-0188 

- De Coninck, D. (2020). Migrant categorizations and European public opinion: Diverging attitudes towards immigrants and refugees. _Journal of Ethnic and Migration Studies_ , _46_ (9), 1667–1686. [https://doi.org/10.1080/1369183X.2019.](https://doi.org/10.1080/1369183X.2019.1694406) [1694406](https://doi.org/10.1080/1369183X.2019.1694406) 

- de Vries, C. E., Hakhverdian, A., & Lancee, B. (2013). The dynamics of voters’ left/ right identification: The role of economic and cultural attitudes. _Political Science Research and Methods_ , _1_ (2), 223–238. https://doi.org/10.1017/psrm.2013.4 

- Dixon, T. L. (2008). Crime news and racialized beliefs: Understanding the relationship between local news viewing and perceptions of African Americans and crime. _Journal of Communication_ , _58_ (1), 106–125. [https://doi.org/10.1111/j.](https://doi.org/10.1111/j.1460-2466.2007.00376.x) [1460-2466.2007.00376.x](https://doi.org/10.1111/j.1460-2466.2007.00376.x) 

- Eberl, J.-M., Meltzer, C. E., Heidenreich, T., Herrero, B., Theorin, N., Lind, F., Berganza, R., Boomgaarden, H. G., Schemer, C., & Strömbäck, J. (2018). The European media discourse on immigration and its effects: A literature review. 

MASS COMMUNICATION AND SOCIETY 71 

_Annals of the International Communication Association_ , _42_ (3), 207–223. [https://](https://doi.org/10.1080/23808985.2018.1497452) [doi.org/10.1080/23808985.2018.1497452](https://doi.org/10.1080/23808985.2018.1497452) 

- The Economist. (2016). _Politisch inkorrekt_ . [https://www.economist.com/europe/](https://www.economist.com/europe/2016/10/06/politisch-inkorrekt) [2016/10/06/politisch-inkorrekt](https://www.economist.com/europe/2016/10/06/politisch-inkorrekt) 

- El Refaie, E. (2001). Metaphors we discriminate by: Naturalized themes in Austrian newspaper articles about asylum seekers. _Journal of Sociolinguistics_ , _5_ (3), 352–371. https://doi.org/10.1111/1467-9481.00154 

- Ellermann, A. (2015). Do policy legacies matter? Past and present guest worker recruitment in Germany. _Journal of Ethnic and Migration Studies_ , _41_ (8), 1235–1253. https://doi.org/10.1080/1369183X.2014.984667 

- Figenschou, T. U., & Ihlebæk, K. A. (2019). Challenging Journalistic Authority: Media criticism in far-right alternative media. _Journalism Studies_ , _20_ (9), 1221–1237. https://doi.org/10.1080/1461670X.2018.1500868 

- Fitzgerald, J., Curtis, K. A., & Corliss, C. L. (2012). Anxious publics: Worries about crime and immigration. _Comparative Political Studies_ , _45_ (4), 477–506. [https://](https://doi.org/10.1177/0010414011421768) [doi.org/10.1177/0010414011421768](https://doi.org/10.1177/0010414011421768) 

- Fondapol. (2021). _Islamist terrorist attacks in the world 1979-2021_ . Fondation pour l’innovation politique. [https://www.fondapol.org/en/study/islamist-terrorist-](https://www.fondapol.org/en/study/islamist-terrorist-attacks-in-the-world-1979-2021/) [attacks-in-the-world-1979-2021/](https://www.fondapol.org/en/study/islamist-terrorist-attacks-in-the-world-1979-2021/) 

- Frey, A. (2020). ‘Cologne changed everything’—the effect of threatening events on the frequency and distribution of intergroup conflict in Germany. _European Sociological Review_ , _36_ (5), 684–699. https://doi.org/10.1093/esr/jcaa007 

- Gabrielatos, C., & Baker, P. (2008). Fleeing, sneaking, flooding: A corpus analysis of discursive constructions of refugees and asylum seekers in the UK Press 1996-2005. _Journal of English Linguistics_ , _36_ (1), 5–38. [https://doi.org/10.1177/](https://doi.org/10.1177/0075424207311247) [0075424207311247](https://doi.org/10.1177/0075424207311247) 

- Galantino, M. G. (2020). The migration–terrorism nexus: An analysis of German and Italian press coverage of the ‘refugee crisis’. _European Journal of Criminology_ , _19_ (2), 259–281. https://doi.org/10.1177/1477370819896213 

- Gessler, T., & Hunger, S. (2021). How the refugee crisis and radical right parties shape party competition on immigration. _Political Science Research and Methods_ , _10_ (3), 524–544. https://doi.org/10.1017/psrm.2021.64 

- Gottlob, A., & Boomgaarden, H. (2020). The 2015 refugee crisis, uncertainty and the media: Representations of refugees, asylum seekers and immigrants in Austrian and French media. _Communications_ , _45_ (s1), 841–863. [https://doi.org/](https://doi.org/10.1515/commun-2019-2077) [10.1515/commun-2019-2077](https://doi.org/10.1515/commun-2019-2077) 

- Greussing, E., & Boomgaarden, H. G. (2017). Shifting the refugee narrative? An automated frame analysis of Europe’s 2015 refugee crisis. _Journal of Ethnic and Migration Studies_ , _43_ (11), 1749–1774. [https://doi.org/10.1080/1369183X.2017.](https://doi.org/10.1080/1369183X.2017.1282813) [1282813](https://doi.org/10.1080/1369183X.2017.1282813) 

- Grimmer, J., & Stewart, B. M. (2013). Text as data: The promise and pitfalls of automatic content analysis methods for political texts. _Political Analysis_ , _21_ (3), 267–297. https://doi.org/10.1093/pan/mps028 

- Harris, C. T., & Gruenewald, J. (2019). News media trends in the framing of immigration and crime, 1990–2013. _Social Problems_ , spz024. [https://doi.org/10.](https://doi.org/10.1093/socpro/spz024) [1093/socpro/spz024](https://doi.org/10.1093/socpro/spz024) 

- Helbling, M., & Meierrieks, D. (2020). Terrorism and migration: An overview. _British Journal of Political Science_ , 1–20. [https://doi.org/10.1017/](https://doi.org/10.1017/S0007123420000587) [S0007123420000587](https://doi.org/10.1017/S0007123420000587) 

72 C. S. CZYMARA 

- Holt, K. (2016). Alternativmedier?: En intervjustudie om mediekritik och mediemisstro. In L. Truedson (Ed.), _Migrationen i mediarna_ (pp. 113–149). Institutet för mediestudier. 

- Holt, K., Ustad Figenschou, T., & Frischlich, L. (2019). Key dimensions of alternative news media. _Digital Journalism_ , _7_ (7), 860–869. [https://doi.org/10.1080/](https://doi.org/10.1080/21670811.2019.1625715) [21670811.2019.1625715](https://doi.org/10.1080/21670811.2019.1625715) 

- Hutter, S., & Kriesi, H. (2021). Politicising immigration in times of crisis. _Journal of Ethnic and Migration Studies_ , 1–25. [https://doi.org/10.1080/1369183X.2020.](https://doi.org/10.1080/1369183X.2020.1853902) [1853902](https://doi.org/10.1080/1369183X.2020.1853902) 

- IVW. (2021). _JUNGE FREIHEIT (woe)_ . https://www.ivw.eu/aw/print/qa/titel/8020 

- Jäckle, S., & König, P. D. (2018). Threatening events and anti-refugee violence: An empirical analysis in the wake of the refugee crisis during the years 2015 and 2016 in Germany. _European Sociological Review_ , _34_ [(6), 728–743. https://doi.org/](https://doi.org/10.1093/esr/jcy038) [10.1093/esr/jcy038](https://doi.org/10.1093/esr/jcy038) 

- Jacobi, C., Van Atteveldt, W., & Welbers, K. (2016). Quantitative analysis of large amounts of journalistic texts using topic modelling. _Digital Journalism_ , _4_ (1), 89– 106. 

- Jacobs, L. (2017). Patterns of criminal threat in television news coverage of ethnic minorities in Flanders (2003–2013). _Journal of Ethnic and Migration Studies_ , _43_ (5), 809–829. https://doi.org/10.1080/1369183X.2016.1217152 

- Jacobs, L., Damstra, A., Boukes, M., & De Swert, K. (2018). Back to reality: The complex relationship between patterns in immigration news coverage and realworld developments in Dutch and Flemish newspapers (1999–2015). _Mass Communication and Society_ , _21_ (4), 473–497. [https://doi.org/10.1080/15205436.](https://doi.org/10.1080/15205436.2018.1442479) [2018.1442479](https://doi.org/10.1080/15205436.2018.1442479) 

- Jacobs, L., & van Spanje, J. (2021). Not all terror is alike: How right-wing extremist and Islamist terror threat affect anti-immigration party support. _International Journal of Public Opinion Research_ , _33_ [(4), 737–755. https://doi.org/10.1093/ijpor/](https://doi.org/10.1093/ijpor/edaa037) [edaa037](https://doi.org/10.1093/ijpor/edaa037) 

- Kaminski, M. (2015). _All the terrorists are migrants_ . Politico.Eu. [https://www.poli](https://www.politico.eu/article/viktor-orban-interview-terrorists-migrants-eu-russia-putin-borders-schengen/) [tico.eu/article/viktor-orban-interview-terrorists-migrants-eu-russia-putin-](https://www.politico.eu/article/viktor-orban-interview-terrorists-migrants-eu-russia-putin-borders-schengen/) [borders-schengen/](https://www.politico.eu/article/viktor-orban-interview-terrorists-migrants-eu-russia-putin-borders-schengen/) 

- Klawier, T., Prochazka, F., & Schweiger, W. (2022). Comparing frame repertoires of mainstream and right-wing alternative media. _Digital Journalism_ , _10_ (8), 1387–1408. https://doi.org/10.1080/21670811.2022.2048186 

- Kovář, J. (2019). A security threat or an economic consequence? An analysis of the news framing of the European Union’s refugee crisis. _International Communication Gazette_ , 1–24. https://doi.org/10.1177/1748048519832778 

- Kovář, J. (2022). Media framing of immigrants in Central Europe in the period surrounding the refugee crisis: Security, negativity, and political sources. _Communications_ . https://doi.org/10.1515/commun-2020-0087 

- Kurthen, H. (1995). Germany at the crossroads: National identity and the challenges of immigration. _International Migration Review_ , _29_ (4), 914–938. [https://](https://doi.org/10.1177/019791839502900404) [doi.org/10.1177/019791839502900404](https://doi.org/10.1177/019791839502900404) 

- Lawlor, A. (2015). Local and national accounts of immigration framing in a cross-national perspective. _Journal of Ethnic and Migration Studies_ , _41_ (6), 918–941. https://doi.org/10.1080/1369183X.2014.1001625 

- Lippmann, W. (1921). _Public opinion_ (10th ed.). Project Gutenberg. [http://www.](http://www.gutenberg.org/ebooks/6456) [gutenberg.org/ebooks/6456](http://www.gutenberg.org/ebooks/6456) 

MASS COMMUNICATION AND SOCIETY 73 

- Lubbers, M., Scheepers, P., & Wester, F. (1998). Ethnic minorities in Dutch newspapers 1990-5: Patterns of criminalization and problematization. _Gazette (Leiden, Netherlands)_ , _60_ (5), 415–431. https://doi.org/10.1177/0016549298060005004 

- Meeusen, C., & Jacobs, L. (2017). Television news content of minority groups as an intergroup context indicator of differences between target-specific prejudices. _Mass Communication and Society_ , _20_ (2), 213–240. [https://doi.org/10.1080/](https://doi.org/10.1080/15205436.2016.1233438) [15205436.2016.1233438](https://doi.org/10.1080/15205436.2016.1233438) 

- Meltzer, C. E., Eberl, J. M., Theorin, N., Heidenreich, T., Strömbäck, J., Boomgaarden, H. G., & Schemer, C. (2020). Media effects on policy preferences toward free movement: Evidence from five EU member states. _Journal of Ethnic and Migration Studies_ , _47_ (15), 3390–3408. [https://doi.org/10.1080/1369183X.](https://doi.org/10.1080/1369183X.2020.1778454) [2020.1778454](https://doi.org/10.1080/1369183X.2020.1778454) 

- Müller, P., & Freudenthaler, R. (2022). Right-wing, populist, controlled by foreign powers? Topic diversification and partisanship in the content structures of German-Language alternative media. _Digital Journalism_ , _10_ (8), 1363–1386. https://doi.org/10.1080/21670811.2022.2058972 

- Mushaben, J. M. (2020). A spectre haunting Europe: Angela Merkel and the challenges of far-right populism. _German Politics and Society_ , _38_ (1), 7–29. https://doi.org/10.3167/gps.2020.380102 

- Nygaard, S. (2019). The appearance of objectivity: How immigration-critical alternative media report the news. _Journalism Practice_ , _13_ [(10), 1147–1163. https://doi.](https://doi.org/10.1080/17512786.2019.1577697) [org/10.1080/17512786.2019.1577697](https://doi.org/10.1080/17512786.2019.1577697) 

- Pottie-Sherman, Y., & Wilkes, R. (2017). Does size really matter? On the relationship between immigrant group size and anti-immigrant prejudice. _International Migration Review_ , _51_ (1), 218–250. https://doi.org/10.1111/imre.12191 

- Quillian, L. (1995). Prejudice as a response to perceived group threat: Population composition and anti-immigrant and racial prejudice in Europe. _American Sociological Review_ , _60_ (4), 586. https://doi.org/10.2307/2096296 

- Roberts, M. E., Stewart, B. M., & Tingley, D. (2019). Stm: An R package for structural topic models. _Journal of Statistical Software_ , _91_ (2), 1–40. [https://doi.](https://doi.org/10.18637/jss.v091.i02) [org/10.18637/jss.v091.i02](https://doi.org/10.18637/jss.v091.i02) 

- Rone, J. (2021). Far right alternative news media as ‘indignation mobilization mechanisms’: How the far right opposed the Global Compact for Migration. _Information, Communication & Society_ , _25_ (9), 1333–1350. [https://doi.org/10.](https://doi.org/10.1080/1369118X.2020.1864001) [1080/1369118X.2020.1864001](https://doi.org/10.1080/1369118X.2020.1864001) 

- Schlueter, E., & Davidov, E. (2013). Contextual sources of perceived group threat: Negative immigration-related news reports, immigrant group size and their interaction, Spain 1996-2007. _European Sociological Review_ , _29_ (2), 179–191. https://doi.org/10.1093/esr/jcr054 

- Schmidt-Catran, A. W., & Czymara, C. S. (2022). Political elite discourses polarize attitudes toward immigration along ideological lines. A comparative longitudinal analysis of Europe in the twenty-first century. _Journal of Ethnic and Migration Studies_ , _49_ [(1), 85–109. https://doi.org/10.1080/1369183X.2022.2132222](https://doi.org/10.1080/1369183X.2022.2132222) 

- Schwemmer, C. (2021). The limited influence of right-wing movements on social media user engagement. _Social Media + Society_ , _7_ [(3), 13. https://doi.org/10.1177/](https://doi.org/10.1177/20563051211041650) [20563051211041650](https://doi.org/10.1177/20563051211041650) 

- Semyonov, M., Raijman, R., & Gorodzeisky, A. (2006). The rise of anti-foreigner sentiment in European societies, 1988-2000. _American Sociological Review_ , _71_ (3), 1988–2000. https://doi.org/10.1177/000312240607100304 

74 C. S. CZYMARA 

- Valentim, V. (2021). Parliamentary representation and the normalization of radical right support. _Comparative Political Studies_ , _54_ (14), 2475–2511. [https://doi.org/](https://doi.org/10.1177/0010414021997159) [10.1177/0010414021997159](https://doi.org/10.1177/0010414021997159) 

- Vestergaard, K. T. (2020). The battle for the public perception: How increases in asylum seekers and media framing affected the perception of the refugee crisis and support for additional measures across the left-right spectrum. _Journal of Contemporary European Studies_ , _28_ (4), 411–433. [https://doi.org/10.1080/](https://doi.org/10.1080/14782804.2020.1773775) [14782804.2020.1773775](https://doi.org/10.1080/14782804.2020.1773775) 

- Vliegenthart, R., & Boomgaarden, H. G. (2007). Real-World indicators and the coverage of immigration and the integration of minorities in Dutch newspapers. _European Journal of Communication_ , _22_ (3), 293–314. [https://doi.org/10.1177/](https://doi.org/10.1177/0267323107079676) [0267323107079676](https://doi.org/10.1177/0267323107079676) 

- von Nordheim, G., Müller, H., & Scheppe, M. (2019). Young, free and biased: A comparison of mainstream and right-wing media coverage of the 201516 refugee crisis in German newspapers. _Journal of Alternative and Community Media_ , _4_ (1), 38–56. https://doi.org/10.1386/joacm_00042_1 

- Westreich, D., & Greenland, S. (2013). The table 2 fallacy: Presenting and interpreting confounder and modifier coefficients. _American Journal of Epidemiology_ , _177_ (4), 292–298. https://doi.org/10.1093/aje/kws412
