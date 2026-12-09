# AD450-Reflection-

What I learned this quarter in AD450 Data Science Development

Ten weeks ago I thought data science meant building models. After a quarter of working with real, messy data, I think it's mostly about earning the right to trust your data first.

I worked with coffee trade data, Netflix catalogs, video game sales, Seattle weather, and Gapminder. Here's what stayed with me:

1. Look at the data before you analyze it. In the coffee trade project, one of Brazil's export values was -2147483648. That's a 32-bit integer overflow sentinel, not a real number. The import file also had country names with hidden leading whitespace, which quietly broke joins. Neither problem would have shown up without a careful first pass. Profiling comes before analysis.

2. Every cleaning choice is a trade-off. On the Netflix dataset, about 30% of directors were missing. I could fill them with "Unknown" and keep every row, or drop the rows and lose 3,107 titles (about 35% of the data). The right answer depends on the question you're asking. I learned to state that decision explicitly instead of making it silently.

3. Correlation is a starting point. In the video game sales project, North American and global sales were strongly correlated (r = 0.941), while Japan and "Other" regions were weakly correlated (r = 0.290). That is a useful signal about where the market is concentrated, but it doesn't explain why. Writing up findings for a business audience taught me to say what the numbers do and don't support.

4. Sometimes the honest answer is "this data can't tell us that." In my consulting project for a global coffee company, one of the five business questions was about sourcing traceability. The data could not support it. Saying so, and explaining why, was more valuable than forcing a chart.

5. Choose the visualization to fit the question. I built bubble, funnel, and candlestick charts in Plotly, then line charts, bar charts, and heatmaps in Matplotlib and Seaborn. Interactive charts are good for exploring. A clean annotated heatmap is often better for communicating.

6. Reproducibility is part of the work. Every project used uv with a locked environment, so anyone can clone it, run uv sync, and get the same results. It's a small habit that makes work much easier to share and trust.

My biggest takeaway is that the skill I'll use most is not any single library. It's asking good questions, checking my assumptions, and explaining results clearly.

Thank you to my instructor and classmates for a great quarter. Next up, I'm applying these skills to more real-world problems.
