# Introduction
* Natural hazards are an increasing problem for our planet
* We need to be better prepared for these and know what to do
* [World of Wild Waters](https://www.woww.no), a [NTNU](https://www.ntnu.edu) initiative, research how we can use immersive simulations to better prepare
    * As a part of this we research different aspects of immersion in AR and how they affect Quality of Experience, more specifically take a look at how occlusion impacts Quality of Experience


# Background
* Motivated by the desire to be better able to handle natural hazards
* Take a look at what
    * Immersion
    * Realism in AR
    * Quality of Experience
* Related work and research that has already been done in regards of occlusion, Quality of Experience, flood visualization, immersive environemnts vs. desktop and the impact of augmented reality


# System Design
### Research Question
> **RQ:** How will the level of occlusion affect the QoE in a Mobile Augmented Reality application?

### Experimental Design
Augmented reality application designed in Unity with ARCore's APIs.
![Application flow](https://github.com/petrepa/TFE4580/blob/master/readmes/media/application_flow.png)

1. Participants is first met with screen (a), and will be instructed to choose either environment 1 or 2
2. Participants completes the tasks guiding them to the end goal of experiencing occlusion as demonstrated in 

#### Environment Difference
Environment 1 has an occlusion algorithm component enable, while environment 2 does not. 
|Environment 1          |  Environment 2|
:-------------------------:|:-------------------------:
![](https://github.com/petrepa/TFE4580/blob/master/readmes/media/occlusion_env_1.png)  |  ![](https://github.com/petrepa/TFE4580/blob/master/readmes/media/occlusion_env_2.png)

### Hypotheses
| Hypothesis  | Explanation |
|-------------|-------------|
| H<sub>0</sub> | Proper occlusion will increase the QoE in a MAR application     |
| H<sub>1</sub> | Proper occlusion will not increase the QoE in a MAR application |

## Experimental Design
A number of participants were gathered to test the system

### Pre-Testing Questionnaire
Before testing, the participants filled out a [pre-testing questionnaire](https://github.com/petrepa/TFE4580/blob/master/Data%20Analysis/Questionnaire%20Copies/pre_testing_questionnaire.pdf), mapping their demographic and previous experience

### Post-Testing Questionnaire
After testing, the participants filled out a [post-testing questionnaire](https://github.com/petrepa/TFE4580/blob/master/Data%20Analysis/Questionnaire%20Copies/post_testing_questionnaire.pdf), mapping their emotions, feel for usability, immersion and overall experience using the experimental application.


# Results
Can be found in the [data analysis jupyter notebook](https://github.com/petrepa/TFE4580/blob/master/Data%20Analysis/TFE4580_questionnaire_data_analysis.ipynb)
# Discussion
# Conclusion

***

# Final result on the project
The project ended up with receiving the final grade of **B**.

The feedback were as follows (in norwegian):
```
Oppgaven er godt gjennomført og er en meget god presentasjon.

Problemstillingen er forholdsvis enkel og presentasjonen er framført med en noe "kort" språkbruk og form.
Alle elementer er beskrevet og diskutert, men det mangler noe på sammenhengen mellom delen og mer utfyllende tekst. 
Dette er spesielt tydelig i innledningen. 
For å bli bedre må denne begynne med en breder kontekst som setter problemet inn i en større sammenheng før man dukker ned på detajnivå.
```