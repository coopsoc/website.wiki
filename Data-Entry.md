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

## Specifics

### Podcasts

In order to extract a podcast URL from a `.mp3` file on Google Drive, you will need to perform the following steps:

1. Get a Google Drive link that points to the `.mp3` file itself, not to the folder containing the `.mp3` file. This can be done by selecting the file in one of the Pubs folders, choosing "more options" in the top-right, and selecting "Open in New Tab".

![podcast_1](https://user-images.githubusercontent.com/14177193/187822905-68df17f0-e26a-46c5-9539-ff1ad3dbab87.png)

2. The Google Drive link of the file should be in the format:

  ```
  https://drive.google.com/file/d/{id}/view
  ```

  `{id}`, in this case, would be a random base-64 string (uppercase, lowercase, digits, punctuation). Take that ID into account.

3. Paste the ID into the following format:

  ```
  https://docs.google.com/uc?export=open&id={id}
  ```

4. Enter that new link into the `PodcastData.js` file.