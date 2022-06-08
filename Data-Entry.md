## Overview

The `data` folder in this repository houses all the raw data that, ideally, should not be hardcoded into code for webpages. They are `.js` files that are imported by webpages themselves (files in the `pages` folder) or by smaller components in those webpages (files in the `components` folder). Below are the structures for each file in `data`.

As time goes on, more and more data will have to be in these individual JS files - eventually, we could either simplify the structure of these files even more, or automate the data-entry process in some way.

## Data structures

`CharityData.js`:

```
event: {
  title: string,
  image: image,
  description: string,
  link: url
}

event_year: event[]

sponsor: {
  name: string,
  image: image,
  link: url
}

upcoming_event: {
  name: string,
  image: image,
  date: date
}

EVENTS: event_year[]
SPONSORS: sponsor[]
UPCOMING: upcoming_event[]
```

`PodcastData.js`:

```
podcast: {
  name: string,
  description: string,
  href: url
}

PODCASTS: podcast[]
```

`TeamData.js`:

```
member: {
  image: image,
  description: string,
  name: string,
  role: string
}

member_row: member[]

section: {
  sectionName: string,
  members: member_row[]
}

subcom: {
  icons: icon[],
  name: string,
  description: string,
  members: string[]
}

year: {
  exec: section[],
  subcoms: subcom[]
}

MEMBERS: year[]
```