---
title: "PokeBase"
summary: "A database management system for Pokemon card vendors. It allows vendors to easily manage their inventory and track sales. The database structure was created in 2nd normal form with the goal of minimizing data redundancy and ensuring data integrity. The system was built using mySQL and vite with a react frontend."
platform: "Desktop / Mobile"
source: "https://github.com/Reptop/PokeBase"
stack: "mySQL, Vite, React"
date: "2025-11-12"
status: "Finished in 2025"
cover: "/projects/pokebase.webp"
gallery: ["/projects/pokebase2.webp", "/projects/pokebase3.webp"]
---

### The idea
For my databases course, I had to create a database management system for a business of my choice. I chose Pokemon card vendors, who need an easy way to manage their inventory and track sales.

### What I built
- **Database:** mySQL, in 2nd normal form to minimize redundant data and keep it consistent
- **Backend:** a few endpoints that share a pool of database connections, hosted on my university's Linux server
- **Frontend:** a React and Vite app where vendors manage inventory and track sales

Most of the logic lives in the database itself. I used **stored procedures** for the main functionality, triggers to protect data integrity, and views to make querying easier for the frontend.

### What I learned
This project let me apply what I learned in my databases course to something real. It's mostly a proof of concept, but I'm very happy with how it turned out, and I hope to use what I learned in future projects.
