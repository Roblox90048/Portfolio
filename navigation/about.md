---
layout: post
title: About
permalink: /about/
comments: true
---

<!-- markdownlint-disable MD033 -->

## As a conversation Starter

Here are some places I have lived.

<comment>
Flags from google + other sources.
</comment>

<!-- The OCS grid grammar styles the container; JavaScript uses its id to add locations. -->
<div class="ocs__grid ocs__grid--card" id="grid_container">
    <!-- content will be added here by JavaScript -->
</div>

<script>
    var container = document.getElementById("grid_container");

    var http_source = "https://upload.wikimedia.org/wikipedia/commons/";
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
        img.alt = location.flag + " Flag";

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

Here are some places I have visited and places I want to visit!

<div class="ocs__grid ocs__grid--card" id="visit_grid_container">
    <!-- content will be added here by JavaScript -->
</div>

<script>
    var visitContainer = document.getElementById("visit_grid_container");
    var base_url = "{{site.baseurl}}/images/about/";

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

    for (const place of places_to_visit) {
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
