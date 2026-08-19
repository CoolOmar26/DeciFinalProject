# Ethics Reflection

## Why is it important to verify data collected from public APIs?

Even though an API is public, the data it returns can still have
errors, missing fields, or be outdated. I checked things like the
shape of my data and missing values before trusting it, so I knew my
analysis was based on good data instead of assuming it was correct.

## Why should data analysts document the source of their data?

Documenting the source shows other people where the data came from and
proves it's trustworthy. I got my data from the official GitHub API,
not from scraping or guessing, so writing that down lets anyone check
it or get the same data again themselves.

## How can missing or inaccurate data affect data analysis and decision-making?

Missing or wrong data can lead to false conclusions. Some repos in my
dataset had no language or license listed, so instead of deleting
those rows I labeled them "Unknown" or "No license." This kept my
analysis honest and accurate instead of hiding gaps or misleading
anyone who looks at the results.
