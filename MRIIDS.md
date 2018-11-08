**mriids (Mapping the Risk of International Infectious Disease Spread)** aims to equip key health decision makers with tools that allow for better readiness and ability to respond in an informed and timely manner to infectious diseases outbreaks. Through a map-based interface and intelligent algorithm that leverages publicly available data, MRIIDS communicates currently reported cases of infectious disease and provides short-term predictions of disease spread across a region. It serves as an international, early warning system that helps mitigate the catastrophic effects of outbreaks by strengthening capacity, supporting resource allocation decisions, and informing public health planning. Seed funding for the pilot project was awarded through USAID’s “Combating Zika and Future Threats: A Grand Challenge for Development” program.

### **Data sources: Real-time infectious diseases outbreak surveillance data**

ProMED reports are based on innovative and informal disease surveillance, which allows ProMED to disseminate information faster than traditional surveillance systems. By relying on local media, professional networks and on-the-ground experts, ProMED is able to highlight occurrences of emerging infectious diseases and outbreaks to its subscribers in near real-time. Reports are curated by specialist moderators who provide expert commentary, supply references to previous reports and to the scientific literature, and put the report in perspective for a diverse readership. These reports are simultaneously sent out to subscribers via email and posted to ProMED's website and are also disseminated by social media, RSS feeds and smartphone apps. www.promedmail.org

HealthMap, a freely available website, delivers real-time intelligence on a broad range of emerging infectious diseases for a diverse audience including libraries, local health departments, governments, and international travelers. HealthMap brings together disparate data sources, including online news aggregators, eyewitness reports, expert-curated discussions and validated official reports, to achieve a unified and comprehensive view of the current global state of infectious diseases and their effect on human and animal health. Through an automated process, updating 24/7/365, the system monitors, organizes, integrates, filters, visualizes and disseminates online information about emerging diseases in 15 languages, facilitating early detection of global public health threats. The HealthMap system is in use by millions each year including the CDC, WHO, DHS, DOD, HHS, and EU, and has been recognized by the National Library of Congress and the Smithsonian. HealthMap surveillance data has been incorporated into the Epidemic Intelligence from Open Sources (EIOS) surveillance system. 

### **Details on the model - case projections, risk of import/export including uncertainty**

The expected number of cases in a country at a given time is modelled as
a Poisson process. The mean of the process depends on past local incidence
as well as importations from other countries. The incidence count in a
given country is thus the sum of the cases linked to local
transmission and imported cases.

The number of infected individuals in a country i at time t is proportional
to the number of individuals infected at any point between the start
of the epidemic up to time t, multiplied by their
infectiousness. The distribution of the serial interval is used as the
infectiousness profile over time.
The model also accounts for the movement into country j
from all countries i by incorporating the probability of movement
from i to j. 

By summing over all countries under consideration,  we obtain an
estimated average rate of new cases in country j in a given interval. 

The model depends on parameters such as the serial
interval, reproduction number and the probability of movement between
countries. Since these
parameters cannot be perfectly observed, there is some uncertainty
associated with the values assigned to them. Furthermore, the
projected incidence counts are random samples from the Poisson distribution described above.

To account for the various sources of uncertainty, the model is run multiple times for a range of plausible values of each
parameter. The output of a single run of the model (simulation) is a
drawn from the  Poisson distribution. The multiple runs thus produce a ``cloud'' of
projected values. For each time point, the projections are reported as an interval
that contains 95% of the projected values from several
simulations. The width of this interval is a measure of the uncertainty
associated with the forecasts.


### **The team:**

**ProMED** - the Program for Monitoring Emerging Diseases - is an Internet-based reporting system and a program of the International Society for Infectious Diseases (ISID). ProMED is dedicated to the rapid global dissemination of information on health events related to emerging and reemerging infectious diseases and toxic events affecting humans, animals, wildlife, and plants. By providing early warning of cases and outbreaks, public health precautions at all levels can be taken in a timely manner to prevent epidemics and save lives.
ProMED is composed of 50 subject matter experts located in 35 countries who actively monitor media, professional networks, and other sources to detect the earliest warning signs of an emerging infectious disease or toxic exposure event. ProMED subscribers often submit reports of cases or findings as well. The team of human, plant, and animal disease experts screen, review, and investigate reports before posting to the network and provide contextual and background commentary. 

ProMED has unprecedented impact and influence within the infectious disease community. ProMED reaches well over 100,000 subscribers and followers multiple times each day. This allows us to call on a huge base of interested parties to provide information and insight into pressing issues and emergency events. It has also allowed ProMED to build a worldwide reputation for transparency, accuracy, and timeliness. ProMED is available in several languages and as regional networks.
www.promedmail.org
www.isid.org

**Imperial College London**

**HealthMap** 
- Since 2006, the HealthMap team, as part of Boston Children’s Hospital’s Computational Epidemiology Lab, has been an established global leader in utilizing online informal sources for disease outbreak monitoring and real-time surveillance of emerging public health threats. 

HealthMap is part of a new generation of health surveillance systems that help supplement existing public health systems by focusing on event-based monitoring of infectious diseases by leveraging Internet news and other electronic media. As a part of research projects and grants, from a variety of sources – such as foundations, government programs, and commercial companies -  the team has expanded on their previous work on the HealthMap system, to develop numerous web-based infectious disease surveillance platforms. These platforms all focus on speeding the time to outbreak detection and on keeping a more sensitive pulse on changes in outbreak progression. 

With over ten years of experience in innovative infectious disease surveillance (digital disease detection), HealthMap has global experience in developing: surveillance, informatics and public health promotion platforms. 

**healthsites.io**