# UniConnect Events

Collaborative website project for CSC1153: Collaborative Website Development Using Git and GitHub.

## Project

UniConnect Events is a responsive university event management website. Students can discover upcoming events, learn about the project, and register their interest.

## Pages

- `index.html` — home page and featured events
- `about.html` — purpose and values
- `events.html` — upcoming event calendar
- `contact.html` — registration and contact form
- `assets/css/styles.css` — shared responsive styling and page components
- `assets/images/` — images used by the public pages

The website uses the root-level `about.html`, `events.html`, and `contact.html` pages as the public navigation destinations. Legacy duplicate drafts and unused assets are not part of the site.

## Group

**Project:** University Event Management System  
**Group:** 01

| Member | Responsibility |
| --- | --- |
| A.O. Rodrigo (SC/CS/2025/14955) | Team leader and repository management |
| M.A.N.A.U. Marasinghe (SC/CS/2025/14956) | Home page |
| R.W.M.I. Wijetillake (SC/CS/2025/14957) | About / information page |
| K.W.M.P.R. Weerasingha (SC/CS/2025/14959) | Events / services page |
| P.D. Lakmuthu (SC/CS/2025/14960) | Contact / registration page |

## How to Run with Docker
1. Install and start [Docker Desktop](https://docker.com).
2. Download or clone this repository and open a terminal inside the folder.
3. Build the image:
   `docker build -t my-website .`
4. Run the container:
   `docker run -d -p 8080:80 my-website`
5. Open `http://localhost:8080` in your browser.
