This project scrapes three sources of UMarlyand campus events - compiling them in one JSON with standardized data for 
query mapping as a part of a greater on-campus AI campus involvement tool.
Below is a brief overview of my code:

Scrapers:
main.py -> this scrapes the official campus events page with Chromeium, and places the events in **events_deduped.json**.
        -> from there, I have convert_events.py standardize language and filter relevant results for query mapping,
        and place it in **events_human.json**. 
        Note that I handled standardizing separately, as events_deduped held particular challenges I wanted to address
        outside of the original function to allow ease of collaboration.
        
terplink_scraper.py -> this scrapes the student organization events calendar, standardizes it, and places it in **events_processed.json**

wellness_scraper.py -> this scrapes on campus mental health events calendar, standardizes it, and places it in **wellness_events.json**


Final Database:
**combine_jaunts.py** -> this takes the three standardized files events_human.json, events_processed.json, wellness_events.json
                         and places them in **combined_events.json**. This is my final product, and is ready for query mapping to 
                         student interests accordingly

Note the following:
- The architecture of my program allows scalability; adding another database requires three steps:
1) scrape (API, Chromium, etc.)
2) standardize (lowercase, filter irrelevant data, convert to base HTML file, etc.)
3) add file to combine_events

Due to the way I standardized my code, adding a file to combine_jaunts is very easy. In fact, I started with one file and added 
another file each time I grew my database!

