Welcome to the data-explorer wiki!

# Design Documents

## Background

The best way to understand a data set, is to be able to get your hands on it, turn it this way and that, and slice it up in whatever way you see fit.  Data Explorer will allow users to get their hands dirty with a data set and really understand the story it tells.

## Functionality and MVP

In the Data Explorer, users will be able to:

1. See a simple chart D3 chart showing (inequality? retirement?) in the US over time
2. Change dimensions over which metrics are aggregated
3. Change metric being measured
4. Add additional dimensions to the chart

Project will include
1. An About modal briefly describing the project, but mostly containing info about the developer
2. A production README

## View

Data Explorer will be a single-page app.  The main focus of the page will be a D3 chart showing the currently configured data.  The right hand side will contain lists of Dimensions and Metrics that can be configured for the chart.

## Architecture and Technologies

This project will use:
1. JavaScript
2. D3 for data visualization
3. Webpack to bundle js files

## Implementation Timeline

#### Day 1

* Get basic site up and running
* Find a good data set
* Get a D3 chart to display a default view
* Load from CSV

#### Day 2

* Make D3 chart generic so that it can handle variable data
* Make dimensions selectable
* Make metrics selectable

#### Day 3

* Adding more than one dimension to the chart

#### Day 4

* Focus on style, readability, and transitions

## Bonus Features

Gamify the app to prompt users to find specific answers hidden in the data, like average income for a specific demographic slice.

