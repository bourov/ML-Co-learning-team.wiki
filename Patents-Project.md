#
# Patents analysis project
Project started on 6/25

## Goal
 make an algorithm that can read full text of a group of patents (starting with a [CSV of patent numbers](https://github.com/evansimpson79/ML-Co-learning-team/blob/master/Patents/gp-search-20170622-225739.csv)), and produce a grouping / clustering, as well as a summary of key words.

## Final result
The finished project consists of a notebook with two main sections. Activities within each section are highly dependent on each other, while the interface between sections is fairly clear.
- Scrape / clean
- Analyze / visualize

## Finished (as of 7/3)
- Setup BeatifulSoup to scrape abstracts from Google patents, [one at a time](https://github.com/evansimpson79/ML-Co-learning-team/blob/master/Patent%20Reduction.ipynb)
- Alternative scraping source [through USPTO](https://www.wolframcloud.com/objects/099fae57-53fe-48c1-a899-998720b4c282)
- Research on clustering algorithms, looks like is possible, see references
- Offline summary file [first look](https://github.com/evansimpson79/ML-Co-learning-team/blob/master/Offline%20Patents.ipynb)
- [First pass visualization](https://github.com/evansimpson79/ML-Co-learning-team/blob/master/Offline%20Patents%20Abstracts.ipynb)
- Code that scrapes the title and abstract from each of the 42 patents from [Google Patents](https://patents.google.com/). 
- Integrated [first iteration](https://github.com/evansimpson79/ML-Co-learning-team/blob/master/Patent%20Reduction.ipynb)

## To do
- Get all abstracts/finish patent full text scraping
- Improve document clustering

## References:
- [US patent office bulk data](http://www.patentsview.org/download/)
- [Patent database links](https://poldham.github.io/Patent-Databases/)
- [EPO API for patent download](http://www.epo.org/searching-for-patents/technical/espacenet/ops.html#tab1)
- [Advanced Text Analysis with SpaCy and Scikit-Learn](https://github.com/JonathanReeve/advanced-text-analysis-workshop-2017/blob/master/advanced-text-analysis.ipynb)
- [Document Clustering with Python](http://brandonrose.org/clustering)