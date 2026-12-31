# Should a grocery chain raise avocado prices by 10%?

Based on the results of the analysis, I'd say test it first. For regular and organic, but for different reasons.

Regular avocados (the charts and code call them conventional) look like a good bet. If the price goes up 10%, I'd expect to sell about 5.5% fewer and still bring in about 4% more money. People complain about avocado prices and then buy them anyway. I'm pretty confident in that one, and I'd still try it in a few cities before touching every store, because it's a lot easier to test a price than to win back customers.

Organic is a different story. One method says raising the price loses money and the other says it makes money, so I don't know. A test is the only way I'd find out.

I'd start in the Midsouth. The Plains actually cares the least about price, but that's only two cities in my data. The Midsouth is next and has eight, so you can raise prices in four and leave the other four alone.

![How much each region cares about price](regions.png)

## Why I didn't trust the first answer

The easy way is to line up prices and sales and see what happens. The problem is sale weeks. When avocados go on sale, people rush for them, and that makes everyone look more price sensitive than they really are. A price that goes up and stays up isn't the same thing.

So I looked for price changes that came from supply. If avocados get more expensive in every other region the same week, that's probably not about what people in your city want.

It made a difference. For regular, a 1% price increase went from costing you 0.78% of sales to 0.59%. For organic, it went from 1.19% to basically nothing, which I don't buy.

## The data had a mistake in it

I'm glad I plotted it first. For four weeks in fall 2017, sales are about three times higher than normal. Boise sold 7 times its usual amount and Los Angeles sold almost nothing, so it looks like the cities got mixed up. I took those weeks out.

![Avocados sold by week, with a spike in fall 2017](millions.png)

The straight lines around December 2018 and late 2020 are just missing weeks.

## How I'd run the test

I'd take the eight Midsouth cities, pick four at random, and raise regular avocado prices by 10% there for 8 weeks. The other four stay the same. I'd stay away from the Super Bowl and Cinco de Mayo, and nobody gets a sale while it's running.

Then I'd compare each city to its own 8 weeks before the test and see how much more sales dropped in the four that went up.

With a 10% increase, you still make more money as long as sales drop by less than about 9%. I'd expect closer to 5% in the Midsouth. If that's what happens, I'd raise the price in more cities. If it's worse than 9%, I'd put the price back. Anywhere in between, I'd swap the two groups and run it again, because I wouldn't trust one test that close.

I picked 8 weeks because sales in these cities drift apart by about 4 or 5% even when nobody changes anything, and waiting longer doesn't help much.

I'd test organic the same way, but separately. If I change both prices at once, I won't know which one did what.

## Where I could be wrong

Organic, mostly. If it gets popular everywhere at once, prices and sales go up together and my method falls apart. I think that's what happened, but I can't prove it.

I controlled for the Super Bowl and Cinco de Mayo. There are probably other big avocado weeks I missed.

This is also revenue, not profit, since I don't know what stores pay for avocados. And it only works if prices go up across the whole city. If one store does it alone, people will just go down the street.

## Data and tools

Weekly prices and sales for 50 US markets, 2017 to 2024, from the Hass Avocado Board, through the [avocado R package](https://github.com/nikdata/avocado) by Nikhil Agarwal. I used Python (pandas, statsmodels and linearmodels) and what I learned in my causal inference course at Georgetown. Claude helped write the code.

To run it, open the notebook in Google Colab, upload `avocado_prices.csv`, and run all the cells.
