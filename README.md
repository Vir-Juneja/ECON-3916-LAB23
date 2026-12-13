# **Reading the Fed: FOMC Minutes as Data**

## **Objective**

I used natural language processing to analyze FOMC meeting minutes and examine how the Federal Reserve's language, sentiment, and uncertainty changed over time in response to economic events.

## **Methodology**

- Loaded the minutes of [YOUR VALUE] FOMC meetings from [YOUR VALUE] to [YOUR VALUE].
- Cleaned the text by converting it to lowercase, keeping only letters, removing stop words, and reducing words to their dictionary form through lemmatization.
- Built a TF-IDF matrix to measure the relative importance of words across meeting minutes.
- Identified the terms with the highest average TF-IDF scores.
- Used short word lists based on the Loughran-McDonald approach to calculate net sentiment and uncertainty for each meeting.
- Plotted sentiment and uncertainty over time and compared changes around four economic events.
- Wrote a function, `tfidf_score()`, to calculate the TF-IDF score of a word in a document directly from the formula.

## **Key Findings**

- My TF-IDF matrix contained [YOUR VALUE] documents and [YOUR VALUE] terms.
- The terms with the highest average TF-IDF scores were [YOUR VALUE].
- The mean net sentiment across all meetings was [YOUR VALUE], and the most negative meeting was [YOUR VALUE].
- When comparing sentiment and uncertainty against the four economic events, I found that [YOUR FINDING].
- My `tfidf_score()` function returned a score of [YOUR VALUE] for the word "coronavirus" in the 15 March 2020 meeting minutes.
- I learned how TF-IDF can identify important terms in financial documents and how sentiment and uncertainty scores can help track changes in the Federal Reserve's language over time.

*I left the missing results as placeholders and omitted the optional Part 6 or Challenge since no results were provided.*
