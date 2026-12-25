# Hi, I'm Surya Vijay

I'm studying Statistics and Data Science at UT Austin, where I'm also pursuing Plan II Honors. I'm interested in software engineering, quant trading, and machine learning.

## Selected projects

### [Citi Bike Demand Forecasting](https://github.com/suryavjay/nyc-bike-demand-optimization)

I analyzed 6.8 million Citi Bike trips using Python and DuckDB to predict demand at 500 stations across NYC. A simple average by hour and day type ended up beating XGBoost on the test week. I then used OR-Tools to figure out where to move bikes between stations. In simulation, this reduced failed pickups and returns by 12.2% compared with leaving bikes in place.

### [Court Lab](https://court-lab-nu.vercel.app)

I built a website that predicts NBA games using regularized logistic regression and team ratings adjusted for opponent strength. Each prediction comes with an explanation and the injury reports available at the time. I also built an archive so you can look back at what the model predicted before tipoff and see how it performed over time.

[Source code (private)](https://github.com/suryavjay/court-lab)

### [FusionCVCP](https://github.com/suryavjay/FusionCVCP)

At UT Dallas's AI Safety Lab, I worked on a 3D object detection model that combines LiDAR and camera data using Cross-View Transformers and CenterPoint. I fixed issues that prevented us from training across multiple GPUs and experimented with different loss functions, learning rates, and batch sizes.

This is my fork of our [shared lab repository](https://github.com/safetylab24/FusionCVCP), which builds on CenterPoint.

### [Waypoint](https://github.com/suryavjay/waypoint-job-feed)

Waypoint collects internship listings from community feeds and company job boards using Python and GitHub Actions. One challenge was figuring out when two listings were for the same job without accidentally filtering out separate openings. I wrote the matching logic, added a limit on retries when requests fail temporarily, and wrote regression tests for both.

### [Aptamer Database](https://github.com/Dkpg21/aptamers_db_project) (private)

I'm working on a research project at UT Austin that uses LLMs to extract and organize aptamer data from scientific papers. I've worked on BM25 retrieval and passing both text and images to the API. I also prototyped a way to keep figures and their captions together using PyMuPDF and helped check annotations against the original papers for a 50-paper benchmark.

### [82-0 Draft Helper](https://github.com/suryavjay/82-0.com-solver)

I built a Chrome extension and a standalone planner for the 82-0 NBA draft game. Both recommend who to draft based on your current roster and projected wins. I fixed a few bugs along the way, including one where the extension would pick up the wrong team. It now checks the visible player pool, skips players who have already been drafted, and lets you click through the overlay.
