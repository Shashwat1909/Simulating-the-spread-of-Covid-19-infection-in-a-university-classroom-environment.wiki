# Background
The Covid-19 pandemic has been prevalent for the past more than a year and has had a severe impact on
the education infrastructure by forcing authorities and administration to put a halt on physical in-person
classes. Classes in schools and universities were mostly conducted on online platforms. But fortunately
with the breakthrough of vaccines against covid-19, we have seen a dip in the rise of covid cases and
universities have started resuming physical in-person classes by mandating the students to get fully
vaccinated. But since none of the vaccines have been able to provide a 100% efficacy against Covid-19
and also, that new Covid-19 variants are emerging within a span of a few months, there is always a risk of
infection to the students in these university classrooms where in-person classes are being conducted.

# Context of the Agent Based Simulation Model

The model assumes that there are 18 individuals present in a university classroom. The classes are
assumed to be functioning during all of the five weekdays. All individuals present in the classroom were
considered to be belonging to the younger age group, since all of them are students. Since a fully
vaccinated status is mandated by the university guidelines to participate in the physical classrooms, all
individuals in this model are considered to be vaccinated against Covid-19. But since none of the
vaccines against Covid-19 have a 100% efficacy, there is always a possibility of risk of infection
associated with these physical in-person classroom sessions.

Latent Period is a very significant aspect and plays a major role in the analysis of the spread of Covid-19.
When a particular person is exposed to the Covid-19 infection, the particular person starts showing
symptoms of infection only after a certain period of time. This time period between the time of getting
infected and the time of showing the first infection symptom is called the Latent Period. During this time
period, the person is infected but is not aware of being infected and hence might eventually unknowingly
end up in spreading the virus by engaging in social gatherings. Thus, the Latent Period is hence a very
important and dangerous aspect of the Covid-19 pandemic. The Latent Period depends on several factors
such as potency of the variant, age of the individual, natural immunity of the infected individual, etc. It
has been observed that the Latent Period in the younger population is longer when compared to the
elderly population. Since all the individuals in this model belong to the young population, the Latent
Period in any infected individual is going to be long enough. The model assumed this Latent Period to be
5 Days in any individual that might get infected by Covid-19 Infection.

For the analysis to be conducted, the Agent Based Simulation Model assumed one particular individual
amongst the 18 individuals present in the classroom to be infected with Covid-19 infection. The 5 days of
the Latent Period is assumed to coincide with the 5 weekdays during which the classes would take place.
Each of the 18 individuals, including the infected individual, is considered to be present in all the five
classes. These 18 individuals have the freedom to choose a completely random seat to sit in each of the 5
classes. Given this scenario and circumstances, the rate of spread of Covid-19 infection is analyzed with
the help of the Agent Based Simulation Model.

# Objective

The objective of the Agent Based Simulation Model is to analyze the impact of the implementation of two
Non-Pharmaceutical Interventions (NPIs) in various degrees of strictness on the spread of Covid-19
Infection in this university classroom environment.

The two NPIs being that are been considered are:
I. Face Masking
II. Social Distancing

The three Level of Strictness that are been observed in the case of Face Mask Usage (1st NPI) are:
a. N-95 Masks
b. Surgical Masks
c. Single Layered Cotton Masks with low thread count

The three Levels of Strictness that are been observed in the case of Social Distancing (2nd NPI) are:
1. 6 feet Social Distancing
2. Alternate Seating (3 feet Social Distancing)
3. No Social Distancing (0 feet Social Distancing)

So, the main problem statement for this work can be taken as: if a particular individual is infected and regularly attends the class during the latent period (5 days in this case), what would be the most effective yet relaxed combination of the above NPIs that must be implemented in order to minimize the spread of Covid-19 infection amongst the other individuals those are present in the classroom.

5. Methodology
The Probability of Risk of Infection for each Level of Strictness for both the NPIs were derived from their respective efficacies. These values were obtained from previous research and work done in this field.

Probability of Risk of Infection in the various Levels of Strictness in the case of Face Mask Usage were as follows:

Level of Strictness of Face Mask Usage                              Probability of Risk of Infection
N-95 Masks                                                                       5%
Surgical Masks                                                                  24%
Single Layered Cotton Mask with lower thread Count                              33%

Probability of Risk of Infection in the various Levels of Strictness in the case of Social Distancing were as follows:
Level of Strictness of Social Distancing                            Probability of Risk of Infection
6 feet social distancing                                                         5%
Alternate seating                                                               24%
No social distancing                                                            33%

Since there are three levels of strictness in both the NPIs, a combination from these two NPIs would give
us a total of nine various combinations of levels of strictness. Since both of these NPIs and their levels of
strictness are mutually independent events occurring simultaneously, the combined probability of risk of
infection can be evaluated by multiplying their individual probability of risk of infections. The combined
risk of infections for each of the nine combinations were thus calculated.

<img width="459" alt="1" src="https://user-images.githubusercontent.com/108042972/175794115-ce4528a0-0e6b-43b1-84c2-febe019b36ad.png">



A very basic ABM has been proposed, using the Python module Mesa. It is a powerful package which
offers many tools to build an ABM framework. Seating arrangements is assumed to be in grid form with 2
rows and 9 individuals sitting in each row. Each individual sitting in each seat in this grid arrangement is
assumed to cover an area of 2ftX2ft.

<img width="125" alt="2" src="https://user-images.githubusercontent.com/108042972/175794330-53f1716e-c409-4ec9-ae15-8be2477fc095.png">

# Results

## Case 1: 6 feet Social Distancing

<img width="505" alt="3" src="https://user-images.githubusercontent.com/108042972/175794348-c06c66af-458f-4be0-9b48-6adfe9d089b8.png">

With each individual covering an area of 2ftX2ft and maintaining a 6ft gap between each other, the
geometric dimensions for the grid seating arrangement was evaluated.

### 1(a) N-95 Face Mask (P=0.25%)

<img width="584" alt="4" src="https://user-images.githubusercontent.com/108042972/175794426-2b24ed0c-c0ae-4969-9638-7dc7b72e6b99.png">


It can be seen that if 6 feet social distance is maintained and all the individuals were wearing N-95 masks,
8 out of 18 individuals in this classroom are infected with the Covid-19 infection by the end of five days.

### 1(b) Surgical Face Mask (P=1.2%)

<img width="586" alt="5" src="https://user-images.githubusercontent.com/108042972/175794435-28ecc004-0f51-4ece-9927-a86d1402f7fb.png">


It can be seen that if 6 feet social distance is maintained and all the individuals were wearing surgical
masks, 9 out of 18 individuals in this classroom are infected with the Covid-19 infection by the end of
five days.

### 1(c) Cotton Face Mask (P=1.65%)

<img width="578" alt="6" src="https://user-images.githubusercontent.com/108042972/175794444-15bacab9-c949-43c4-9848-fcda31c20838.png">

It can be seen that if 6 feet social distance is maintained and all the individuals were wearing single
layered cotton masks with lower thread count, 9 out of 18 individuals in this classroom are infected with
the Covid-19 infection by the end of five days. It should be also noted that although the final outcome is
the same as the previous case, the increase in covid infection has a steeper increase in this case where the
quality of face mask was relaxed.

## Case 2: Alternate seating (3ft gap)


<img width="596" alt="7" src="https://user-images.githubusercontent.com/108042972/175794450-b8a55503-cabd-4f03-8319-73a943f5e829.png">


With each individual covering an area of 2ftX2ft and maintaining a 3ft gap between each other, the
geometric dimensions for the grid seating arrangement was evaluated.

### 2(a) N-95 Face Mask (P=2%)

<img width="589" alt="8" src="https://user-images.githubusercontent.com/108042972/175794457-e920aab8-0084-450f-9e44-48575b7021d2.png">


It can be seen that if alternate seating is observed and all the individuals were wearing N-95 masks, 8 out
of 18 individuals in this classroom are infected with the Covid-19 infection by the end of five days.

### 2(b) Surgical Face Mask (P=9.6%)

<img width="599" alt="9" src="https://user-images.githubusercontent.com/108042972/175794463-87438954-6f72-434e-a9cb-16f1816cc942.png">


It can be seen that if alternate seating is observed and all the individuals were wearing cotton masks, 12
out of 18 individuals in this classroom are infected with the Covid-19 infection by the end of five days.

### 2(c) Cotton Face Mask (P=13.2%) 

<img width="598" alt="10" src="https://user-images.githubusercontent.com/108042972/175794468-27be0f0b-46f9-41b8-a766-0d64a7d9ef23.png">


It can be seen that if alternate seating is observed and all the individuals were wearing single layered
cotton masks with lower thread count, 16 out of 18 individuals in this classroom are infected with the
Covid-19 infection by the end of five days.

## Case 3: No Social Distancing (0ft gap)

<img width="599" alt="11" src="https://user-images.githubusercontent.com/108042972/175794474-af4d3652-303f-4cc5-9844-4ca348f37c61.png">

With each individual covering an area of 2ftX2ft and maintaining a 0ft gap between each other, the
geometric dimensions for the grid seating arrangement was evaluated.

### 3(a) N-95 Face Mask (P=4.75%)

<img width="604" alt="12" src="https://user-images.githubusercontent.com/108042972/175794511-5b78a08a-6501-4b7c-abb9-d53e36968c7b.png">


It can be seen that if no social distancing is observed and all the individuals were wearing N-95 masks, all
18 out of 18 individuals in this classroom are infected with the Covid-19 infection by the end of five days.

### 3(b) Surgical Face Mask (P=22.8%)

<img width="604" alt="13" src="https://user-images.githubusercontent.com/108042972/175794512-dbe7c567-9f75-4c37-96b0-fba59c0b2a06.png">


It can be seen that if no social distancing is observed and all the individuals were wearing surgical masks,
all 18 out of 18 individuals in this classroom are infected with the Covid-19 infection by the end of five
days.

### 3(c) Cotton Face Mask (P=31.35%)

<img width="606" alt="14" src="https://user-images.githubusercontent.com/108042972/175794513-8ef4eba4-47fa-4a62-b558-42522e8df0f4.png">


It can be seen that if no social distancing is observed and all the individuals were wearing single layered
cotton masks with lower thread count, all 18 out of 18 individuals in this classroom are infected with the
Covid-19 infection by the end of five days.

# Conclusions

<img width="598" alt="15" src="https://user-images.githubusercontent.com/108042972/175794514-9ee20a97-e68d-4810-b0d6-91202dfbce0c.png">


The least damage was seen to be occurring with 8 individuals getting infected by the end of 5 days in 6 ft
social distancing and alternate seating when N-95 Masks were used. But since 6 feet Social Distancing is
not practically feasible due to geometric constraints of a regular university classroom, the combination of
N-95 Mask and alternate seating seems to be the most effective and implementable. It must also be
observed that N-95 Mask with Alternate Seating showed better results than Surgical Mask and Cotton
Mask with 6ft Social Distancing. This shows that the quality of face masks cannot be compromised just
by increasing the Social Distancing. Also, the case of No Social Distancing is also very interesting since
irrespective of the quality of the mask, the entire class of 18 individuals were getting infected by the end
of five days. This shows that social distancing cannot be ignored just by improving the quality of masks.

# Future Scope

There are many assumptions made during the analysis as well as while constructing the agent based
simulation model. One of the major assumptions that was taken was generalizing many important aspects
like vaccine efficacy, body immunity, latent period, etc. in all individuals present. A more in-depth survey
and analysis can further make the analysis more precise.

One of the major limitations of this model was that the movement of the instructor in the classroom was
not accounted for in this work. Moreover, the time period of each class duration was not considered while
building this Agent Based Simulation Model. Future works can work in order to bring these aspects into
consideration thereby making the analysis more accurate and realistic. Lastly, Future works can also
consider conducting the sensitivity analysis of the results achieved


