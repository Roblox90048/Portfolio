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

## Places I Have Visited & Want to Visit

Here are some places I have visited and places I want to visit!

<div class="ocs__grid ocs__grid--card" id="visit_grid_container"></div>

<script>
    const base_url = "{{site.baseurl}}/images/about/";

    // Grid 1: Places I have lived
    const livedContainer = document.getElementById("grid_container");
    const living_in_the_world = [
        {"flag": "ca_flag.svg", "greeting": "Hey", "description": "California - forever"},
        {"flag": "in_flag.svg", "greeting": "Namaste", "description": "Born in India"}
    ];

    for (const location of living_in_the_world) {
        const card = document.createElement("div");
        card.className = "ocs__grid-cell";

        const img = document.createElement("img");
        img.className = "ocs__image-frame ocs__image-frame--thumbnail";
        img.src = base_url + location.flag;
        img.alt = location.description;

        const desc = document.createElement("p");
        desc.textContent = location.description;

        const greet = document.createElement("p");
        greet.textContent = location.greeting;

        card.appendChild(img);
        card.appendChild(desc);
        card.appendChild(greet);
        livedContainer.appendChild(card);
    }

    // Grid 2: Places I have visited & want to visit
    const visitContainer = document.getElementById("visit_grid_container");
    const places_to_visit = [
        {"image": "capitol.jpg", "title": "Washington, D.C. & U.S. Capitol", "status": "Visited"},
        {"image": "eiffel_tower.jpg", "title": "Paris, France — Eiffel Tower", "status": "Want to Visit"},
        {"image": "mount_everest.jpg", "title": "Mount Everest", "status": "Want to Visit"}
    ];

    for (const place of places_to_visit) {
        const card = document.createElement("div");
        card.className = "ocs__grid-cell";

        const img = document.createElement("img");
        img.className = "ocs__image-frame ocs__image-frame--thumbnail";
        img.src = base_url + place.image;
        img.alt = place.title;

        const title = document.createElement("p");
        title.textContent = place.title;

        const status = document.createElement("p");
        status.textContent = place.status;

        card.appendChild(img);
        card.appendChild(title);
        card.appendChild(status);
        visitContainer.appendChild(card);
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

### 2D Gaming & What I Want to Learn

After exploring the 2D gaming examples in class, here is what I want to learn next:

- 🎮 **Sprites & Animation:** How to animate characters using sprite sheets and keyboard controls
- 🧱 **Collision & Physics:** How games detect when a player hits walls, platforms, or enemies
- 🗺️ **Game Levels & Scoring:** How to design custom backgrounds, track scores, and build a game loop in JavaScript

