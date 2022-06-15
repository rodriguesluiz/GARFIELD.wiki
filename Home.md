# Introducting GARFIELD, A Recommender System for Personalizing Gamified Learning.
![](https://github.com/rodriguesluiz/GARFIELD/blob/main/garfielddemogif.gif)

GARFIELD, the Gamification Automatic Recommender for Interactive Education and Learning Domains, is a recommender system for personalizing gamification built upon data from real experiences. Its goal is to indicate the most suitable gamification design according to students' characteristics and the expected intrinsic motivation level. 

The reason we need GARFIELD is that, while gamification has the potential to maximize motivation, which is central for learning, it does not always work, possibly due to design limitations. Researchers have developed strategies to improve gamification designs through personalization, but most of those are based on theoretical understanding of game elements and their impact on students, instead of considering real interaction data. Thereby, they are limited because _potential_ experiences might not reflect _real_ experiences. To address this gap, we developed GARFIELD.

With GARFIELD, practitioners have technological support to help them personalize their gamified practices aiming to overcome the limitations of the one-size-fits-all approach. For instance, instructors can use it to deploy user-centered gamification, based on class overall characteristics, and to define individualized designs according to each student's characteristics. Hence, bridging the gap between academic research and interested parties, such as companies and non-profit organizations, so they can benefit from our AI-based system to maximize learning everywhere, to everyone, without the need for monetary investments.

To the best of our knowledge, GARFIELD is the first model that guides practitioners and instructors on how to personalize gamification based on empirical data from _real_ usage. While its recommendations are limited to moderate predictive power, compared to the ground truth, at the time of writing this document, we believe it provides practitioners with a reliable starting point and paves the way for researchers to expand and improve it in future research.

# Using GARFIELD

At this moment, GARFIELD is an interactive, web-based system built using the R software environment (https://www.r-project.org/), the Shiny package specifically. Whereas we are working to facilitate running it (_stay tuned_), here's how you can start using GARFIELD today:

- Requirements: 
1. You must have R installed in your machine. 
2. The following R packages are necessary too: shiny, ggplot2, nnet. But, those will be installed (if don't have them yet) once you completed the steps described next.

- Step-by-step to run GARFIELD
1. Clone this project
2. Open your R environment
3. Change your working directory to the one wherein you placed the files downloaded from this project
4. Run the full script from the 'app.R' file
5. That's it. By this moment you should be having GARFIELD running!

# Contact and References

If you are interested in learning more about GARFIELD, here's what you can do:
- Contact us: Luiz Rodrigues (lalrodrigues@usp.br) or Seiji Isotani (sisotani@icmc.usp.br)
- Read the short paper describing GARFIELD's development: _L. Rodrigues, A. Toda, F. Pereira, P. T. Palomino, A. C. T. Klock, M. Pessoa, D. Oliveira, I. Gasparini, E. H. Teixeira, A. I. Cristea, and S. Isotani (2022). GARFIELD: A Recommender System to Personalize Gamified Learning. Artificial Intelligence in Education. AIED 2022. Springer, Cham._
