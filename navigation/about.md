---
layout: post
title: About
permalink: /about/
comments: true
---

<!-- markdownlint-disable MD033 -->

## As a Conversation Starter

Here are some places I have lived.

<div class="ocs__grid ocs__grid--card" id="grid_container"></div>

<script>
    var container = document.getElementById("grid_container");
    var http_source = "https://wikimedia.org";
    var living_in_the_world = [
        {"flag": "0/01/Flag_of_California.svg", "greeting": "Hey", "description": "California - forever"},
        {"flag": "4/41/Flag_of_India.svg", "greeting": "Namaste", "description": "Born in India"},
    ];

    for (const location of living_in_the_world) {
        var gridItem = document.createElement("div");
        gridItem.className = "ocs__grid-cell";

        var img = document.createElement("img");
        img.className = "ocs__image-frame ocs__image-frame--thumbnail";
        img.src = http_source + location.flag;
        img.alt = location.description;

        var description = document.createElement("p");
        description.textContent = location.description;

        var greeting = document.createElement("p");
        greeting.textContent = location.greeting;

        gridItem.appendChild(img);
        gridItem.appendChild(description);
        gridItem.appendChild(greeting);
        container.appendChild(gridItem);
    }
</script>

## Places I Have Visited & Want to Visit

Click a button below to filter my travel list using JavaScript!

<div style="margin-bottom: 12px;">
    <button onclick="renderPlaces('All')">Show All</button>
    <button onclick="renderPlaces('Visited')">Visited</button>
    <button onclick="renderPlaces('Want to Visit')">Want to Visit</button>
</div>

<div class="ocs__grid ocs__grid--card" id="visit_grid_container"></div>

<script>
    var visitContainer = document.getElementById("visit_grid_container");
    var base_url = "/portfolio/images/about/";

    var places_to_visit = [
        {
            "image": "capitol.jpg",
            "title": "Washington, D.C. & U.S. Capitol",
            "status": "Visited"
        },
        {
            "image": "eiffel_tower.jpg",
            "title": "Paris, France — Eiffel Tower",
            "status": "Want to Visit"
        },
        {
            "image": "mount_everest.jpg",
            "title": "Mount Everest",
            "status": "Want to Visit"
        }
    ];

    function renderPlaces(filter) {
        visitContainer.innerHTML = "";
        for (const place of places_to_visit) {
            if (filter === "All" || place.status === filter) {
                var gridItem = document.createElement("div");
                gridItem.className = "ocs__grid-cell";

                var img = document.createElement("img");
                img.className = "ocs__image-frame ocs__image-frame--cover ocs__image-frame--thumbnail";
                img.src = base_url + place.image;
                img.alt = place.title;

                var title = document.createElement("p");
                title.textContent = place.title;

                var status = document.createElement("p");
                status.textContent = place.status;

                gridItem.appendChild(img);
                gridItem.appendChild(title);
                gridItem.appendChild(status);
                visitContainer.appendChild(gridItem);
            }
        }
    }

    renderPlaces("All");
</script>

### Journey through Life

Here is where I have been and lived:

- 🏫 I went to Monterey Ridge Elementary for elementary school
- 🏫 For middle school I went to Oak Valley Middle School
- 🏫 I am currently at Del Norte High School
- 🏙️ I live in San Diego

### Culture, Family, and Fun

Everything for me, as for many others, revolves around family and friends.

- 👨‍👩‍👦‍👦 I have 2 other brothers (a family of 5)
- 🇮🇳 I was born in India and have a lot of relatives who live there
- 💻 I enjoy coding and building projects for this site!

### Coding & Goals at DNHS

- 🛠️ **Tools I'm using:** HTML, JavaScript, Markdown, Jekyll, and Git/GitHub
- 🎯 **My Goal:** Build interactive web projects and learn how frontend JavaScript connects to backend systems
