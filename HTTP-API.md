Run via: `cargo run --bin bookrssd`

## Audiobook

- `GET /audiobooks?<query>`
  Fetch a list of audio books. Available filters:
    - `author_id`
    - `series_id`
    - `speaker_id`
    - `translation`
- `GET /audiobooks`
  Fetch a list of all audio books
- `GET /audiobook/<id>`
  Fetch audio book by id

## Author

- `GET /authors?<query>`
  Fetch a list of authors. Available filters:
    - `language`
- `GET /authors`
  Fetch a list of all authors
- `GET /author/<id>`
  Fetch author by id

## Speaker

- `GET /speakers?<query>`
  Fetch a list of speakers. Available filters:
    - `language`
- `GET /speakers`
  Fetch a list of all speakers
- `GET /speaker/<id>`
  Fetch speaker by id

## Series

- `GET /series?<query>`
  Fetch a list of all book series. Available filters:
    - `author_id`
    - `translation`
- `GET /series`
  Fetch a list of all book series
- `GET /series/<id>`
  Fetch a book series by id

## Parts

- `GET /parts/<audiobook_id>`
  Fetch a list of parts that belong to the audio book with the id
- `GET /part/<id>`
  Fetch the actual binary file that contains the part

## Cover art

- `GET /cover/<part_id>.jpg`
  Fetch a podcast cover art image

## RSS Feeds

- `GET /series_rss/<slug>`
  Fetch a podcast feed for a series
- `GET /audiobook_rss/<slug>`
  Fetch a podcast feed for a single book
