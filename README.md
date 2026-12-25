# Hi, I'm Surya Vijay

I'm a UT Austin student studying Statistics and Data Science and pursuing Plan II Honors. I'm interested in software engineering, quant trading, and machine learning.

## Selected Projects

### [Citi Bike Demand Forecasting & Fleet Optimization](https://github.com/suryavjay/nyc-bike-demand-optimization)

I used Python and DuckDB to analyze 6.8 million trips and forecast demand at 500 NYC stations. A simple average by hour and day type outperformed XGBoost on the test week. I used those forecasts to plan bike transfers with OR-Tools, reducing failed pickups and returns by 12.2% in simulation compared with leaving bikes in place.

### [Court Lab — NBA Forecasting](https://court-lab-nu.vercel.app)

I built an NBA forecasting site with regularized logistic regression, opponent-adjusted team ratings, and timestamped injury-report context. I added explanations for predictions, chronological model evaluation, and an archive that preserves forecasts made before tipoff. [Source code (private)](https://github.com/suryavjay/court-lab).

### [FusionCVCP — 3D Object Detection](https://github.com/suryavjay/FusionCVCP)

At UT Dallas's AI Safety Lab, I co-developed a LiDAR-camera fusion model combining Cross-View Transformers and CenterPoint, resolving training errors to enable multi-GPU training and tuning loss functions, learning rates, and batch sizes. This fork preserves our [shared lab repository](https://github.com/safetylab24/FusionCVCP), which builds on CenterPoint.

### [Waypoint — Internship Data Pipeline](https://github.com/suryavjay/waypoint-job-feed)

A Python pipeline that collects public internship listings from community feeds and employer job boards, with scheduled updates through GitHub Actions. I implemented duplicate matching across boards that preserves distinct job postings, added bounded retries for transient failures, and wrote regression tests for both behaviors.

### [Aptamer Database — UT Austin Research](https://github.com/Dkpg21/aptamers_db_project) (private repository)

I contribute to a UT Austin research project that uses LLMs to curate aptamer data from scientific papers. My work includes BM25 retrieval, text-and-image API inputs, a PyMuPDF prototype that preserves a scientific figure and its caption, and annotation and source-paper checks for a 50-paper benchmark.

### [82-0 Draft Helper — NBA Pick Recommendations](https://github.com/suryavjay/82-0.com-solver)

I built a Chrome extension and standalone planner that rank available players for the 82-0 NBA draft game using roster scoring and projected wins. I fixed stale team detection by matching the visible player pool, prevented recommendations for already-drafted players, and corrected overlay behavior that interfered with page clicks.
