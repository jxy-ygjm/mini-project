[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/X8qC8wqs)
# DS105A (2025/2026) - ✍️ Mini Project 2

![](figures/banner.png)

**Author:** Xuanyang Ji [(jxy-ygjm)](https://github.com/jxy-ygjm/)

This project is part of the [LSE DS105A Autumn Term 2025/2026](https://lse-dsi.github.io/DS105/2025-2026/autumn-term/course-info.qmd) course and aims to answer the question: **"Where are the areas in London with poor transport connectivity?"** with data from the [TfL Journey Planner API](https://api.tfl.gov.uk) and the [ONS Postcode Directory](https://data.london.gov.uk/dataset/postcode-directory-for-london-exp5p/).

The timeline of the project was quite short, so I decided to address it the following way: By reviewing literature, I understood that the connectivity in south and north London is actually quite different. I then decided to focus on invetigate the difference of connectivity for north and south London rather than investigate all the point. To do so, I set a reference point (Oxford Circus) and then choose the 4 point to analyse based on distance for both north and south. I then clean the data, transform the result I want, and then using these data to analyse and visualise to find insight.

My answer to the question is: North London has better connectivity compare to South London. 

I also guess and test the reason for the answer may because the first transport for south london is bus, which leads to higher duration, cost and complexity fo journey. 

Check out the [REPORT.md](REPORT.md) to understand how I arrived at this conclusion.


## 📂 Repository Structure

If you decide to clone this project and try to replicate my analysis, you will eventually end up with the following structure:

```output
/
├── NB01-Data-Collection.ipynb        
├── NB02-Data-Transformation.ipynb   
├── NB03-Exploratory-Data-Analysis.ipynb      
├── REPORT.md                         
├── README.md                         
├── data/
│   ├── raw/
│   │   ├── london_postcodes-ons-postcodes-directory-feb22.csv         # you will have to download this
│   │   └── *.json 
│   └── processed/
│       ├── london_transport.csv
│       └── london_transport.db
└── .env                              # you will have to create this
```

## How to Run

1. Register for a TfL API key at [api-portal.tfl.gov.uk](https://api-portal.tfl.gov.uk/)

2. Clone this repository to your local machine

    ```bash
    git clone git@github.com:lse-ds105/mini-project-2-ds105a-2025-jxy-ygjm.git
    ```

3. Create a `.env` file in the root directory and add your TfL API key:

    ```text
    API_KEY=your_key_here
    ```

4. Install the additional Python packages if you haven't already:
    ```bash
    pip install requests
    pip install pandas
    pip install python-dotenv
    pip install geopy
    ```

5. Download the [ONS Postcode Directory](https://data.london.gov.uk/dataset/postcode-directory-for-london-exp5p/) and save it to the `data/raw/` folder.

6. Run `NB01` to collect the data. 

    Variables
    - `reference_point`: the postcode for reference point, if you want to analyse connectivity in other point, please change it.
    - `postcodes`: this is a list of postcode we want to investigate, if you watn to analyse other point, please change the postcode in it.

    Data
    - `*.json`: many json file named with `<postcode>_<whether_weekday>_<whether_peak>.json` will be created in this notebook, it includes all the information of postcode in specific day and time. This is the data we mainly want to investigate.

    This will populate the `data/raw/` folder with the raw JSON data.

7. Run `NB02` to recreate the `data/processed/` data.

    Variables
    - `reference_point`: the postcode for reference point, if you want to analyse connectivity in other point, please change it.

    Data
    - `london_transport.csv`: this is a CSV file that include all the information needed to find insights, including this file is completely optional because the insight is mainly produced using database, however, in NB03, there are guides for people to use this CSV for those prefer.
    - `london_transport.db`: this is a database for all the information needed to find insights, the structure is illustrated in [REPORT.md](REPORT.md)

    This will populate the file to  `data/processed/` folder.

8. Browse `NB03` to see how I explored the data and generated the insights curated for the [REPORT.md](REPORT.md).

    The diagram is populated to `figures/` folder

# 📟 Get in touch

If you like my work, get in touch with me on [LinkedIn](https://www.linkedin.com/in/jixuanyang/) or [GitHub](https://github.com/jxy-ygjm/).
