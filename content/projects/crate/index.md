---
title: "Crate"
description: "Music library and DJ tool"
status: active
weight: 5
---

{{< carousel label="Crate screenshots" titles="Crate music library and audio player|DJ Graph and transition notes|Crate download|Crate tagging|Crate completed download" images="images/library.png,images/dj-graph.png,images/bookmark.png,images/artist.png,images/genre.png,images/download.png,images/done.png" >}}

## Project status: Active (Aug 2025 - current)

## Overview

Crate is a music app where I can download, organize, and listen to songs. It started off as a local YouTube to MP3 converter and has evolved into a full music app that has replaced streaming services for me.

## Architecture

The app runs on my laptop with a frontend built in vanilla JavaScript, HTML, and CSS and a Python Flask backend. It also uses:
- YouTube to search for and download songs
- LLM to tag audio files with the song title, artist, and genre
- Local file system to store audio files
- SQLite to store the library index and DJ graph data

{{< diagram src="images/architecture.svg" alt="Architecture diagram" >}}


## Core flows

### Search for songs

![search](images/search.png)

The first step is to search for songs that I want to download. It queries Youtube and Youtube Music for songs that match the search query using [ytmusicapi](https://pypi.org/project/ytmusicapi/). Because it searches Youtube and Youtube Music separately, the server combines the results it get from the two sources and ranks them depending on how close they are to the search term. Songs that are already in the library are flagged to avoid downloading the same song multiple times.

Search is debounced to prevent triggering search API calls to Youtube as I'm typing. Search query is also embedded in the URL to persist search history in the browser so I can go back and forth different searches.

### Download songs


<!-- ![download](images/download.png) -->

<!-- {{< diagram src="images/session.svg" alt="Architecture diagram" >}} -->

<!-- ![tagging](images/tagging.png) -->

{{< diagram src="images/download-pipeline.svg" alt="Pipeline" >}}

Clicking the download button will start the download process. The server creates a session thread with a dedicated file directory for every download. It uses [yt-dlp](https://pypi.org/project/yt-dlp/) to download the best available audio stream from Youtube. Once the audio file is downloaded, it is converted to MP3 at 320 kbps bit rate with [FFmpeg](https://www.ffmpeg.org/). This is needed because audio files from Youtube are usually in WebM or M4A formats.

Then the audio files go through a tagging process where the app adds ID3 tags for the song's title, artist and genre to the MP3 file. This is key to having an organized library and is a tedious process if you have to do it manually. The first iteration used OpenAI's nano model for extracting them from the downloaded filename, but it now uses Qwen 4B locally via Ollama.

Tagging is the last step of the download flow. Once the audio file is tagged, it is moved from the download session directory to the library directory. Before moving the file to the library, the app does a final duplicate check and requires user confirmation if a possible duplicate is detected.

### Library index

I keep an index of the library in SQLite and keep it synced with the audio files in my file system periodically. The index also updates when a song is added, updated, or removed. The app initially didn't have an index and always read from the file system, but it started to slow down once I got to 1000+ songs. I added the index so that the server has quicker access to the library catalogue. Having this index also allows us to do filtering and searching directly in SQL.

![index](images/idx.png)

### Virtualization

Another thing that I did was adding virtualized elements in the library view to speed up browser rendering. The library page started to lag once it reached 1000+ song rows. With virtualized elements, the app calculates and renders songs that are within the user's viewport, but the rest are not rendered. Instead, spacer rows are inserted above and below of the list to reflect the full list and scroll bar position correctly. As the user scrolls, the app adjusts the height of the top and bottom spacer rows and updates the rendered songs.

### DJ Graph

![dj-graph](images/dj-graph.png)

DJ Graph is where I keep track of songs that work well together from practice. Songs appear as nodes and edges between them represent transitions. I can add notes to songs and transitions and explore different paths through the graph.

I can also import a track list from Rekordbox to create songs and connections in that order. If I've already added a song or transition, the graph reuses it, so different track lists can build on the same set of connections.
