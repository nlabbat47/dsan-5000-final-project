# Pitch Sequencing in the 2025 MLB Season

Pitchers and catchers spend a lot of time planning sequences. In fact, baseball is often compared to a game of chess, with batters and pitchers constantly trying to trick the other. And it would make sense that the success of one pitch is based on the previous one. I wanted to test that theory.

What is interesting is that the data supports it. Pitchers that repeat pitches get more swings and misses, and save more runs than pitchers that don’t. However, when a model already knows the information of the current pitch, giving it information on a previous pitch did not improve predictions.

So many different variables go into the battle between a pitcher and a hitter, including timing or movement. A pitcher who tosses a fastball and then a changeup is counting on the hitter’s timing being off. A pitcher who throws two curveballs is banking on the hitter not being able to track the movement.

I wanted to know:

- Do some back-to-back pitch combinations get better results than others?
- Do certain pitcher archetypes benefit from different sequencing?
- Once we account for the current pitch, does the previous pitch help to predict what will happen?

The website is built with Quarto. The landing page is `index.qmd`, the non-technical report is `report/report.qmd`, and each technical step is a notebook in `technical-details/`.

## How to run

1. Install the dependencies:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn scipy pyarrow pybaseball jupyter
   ```

   Quarto is needed to render the site: https://quarto.org

2. Run the notebooks in this order. Each one reads the output of the one before it.

   1. `technical-details/data-collection/main.ipynb` downloads the raw data from Baseball Savant into `data/raw-data/` (about 10 minutes)
   2. `technical-details/data-cleaning/main.ipynb` builds `data/processed-data/pitch_pairs_2025.parquet`
   3. `technical-details/eda/main.ipynb`
   4. `technical-details/unsupervised-learning/main.ipynb`
   5. `technical-details/supervised-learning/main.ipynb`

3. Render the website with `quarto render`. The site is written to `_site/`.

The `data/` folders are not stored in the repository, following the course rules. Running the collection notebook recreates them.

## Dependencies

Python 3 with pandas, numpy, matplotlib, seaborn, scikit-learn, scipy, pyarrow, and pybaseball. Developed in Ubuntu on WSL.
