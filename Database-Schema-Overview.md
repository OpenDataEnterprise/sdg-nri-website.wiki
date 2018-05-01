# Main Tables

These tables hold the data for primary records of interest.

## `resource`

### Description

### Fields

- uuid : UUID PRIMARY KEY DEFAULT uuid_generate_v1mc()
- content_type_id : INTEGER REFERENCES content_type (id)
- country_id : CHARACTER(3) REFERENCES country (iso_alpha3)
- title : TEXT NOT NULL
- organization : TEXT
- url : TEXT NOT NULL
- date_published : TIMESTAMPTZ
- image_url : TEXT
- description : TEXT
- tags : TEXT[]
- notes : TEXT
- publish : BOOLEAN DEFAULT FALSE
- tsv : TSVECTOR
- created_at : TIMESTAMPTZ NOT NULL DEFAULT now()
- updated_at : TIMESTAMPTZ NOT NULL DEFAULT now()

### Notes

- Currently, only the month and year are used from the `date_published` field. Although it's best to maintain accuracy if possible, the specific day and time can be set to any values.
- The `tags` field should automatically be kept updated by a trigger function. Please edit any associated tags through the `resource_tags` associative table rather than this field.

## `submission`

### Description

### Fields
- uuid : UUID PRIMARY KEY DEFAULT uuid_generate_v1mc()
- resource_id : UUID REFERENCES resource (uuid)
- status_id : INTEGER REFERENCES submission_status (id)
- submitter_country_id : CHARACTER(3) REFERENCES country (iso_alpha3)
- submitter_name : TEXT
- submitter_organization : TEXT
- submitter_title : TEXT
- submitter_email : TEXT
- submitter_city : TEXT
- tags : TEXT[]
- notes : TEXT
- created_at : TIMESTAMPTZ NOT NULL DEFAULT now()
- updated_at : TIMESTAMPTZ NOT NULL DEFAULT now()

### Notes

## `news`

### Description

### Fields
- uuid : UUID PRIMARY KEY DEFAULT uuid_generate_v1mc()
- title : TEXT NOT NULL
- organization : TEXT
- url : TEXT
- description : TEXT
- tags : TEXT[]
- published_at : TIMESTAMPTZ NOT NULL DEFAULT now()
- publish : BOOLEAN NOT NULL DEFAULT FALSE 
- created_at : TIMESTAMPTZ NOT NULL DEFAULT now()
- updated_at : TIMESTAMPTZ NOT NULL DEFAULT now()

### Notes

## `events`

### Description

### Fields
- uuid UUID PRIMARY KEY DEFAULT uuid_generate_v1mc()
- title TEXT NOT NULL
- url TEXT
- description TEXT
- start_time TIMESTAMPTZ NOT NULL
- end_time TIMESTAMPTZ
- locations TEXT[]
- tags TEXT[]
- publish : BOOLEAN NOT NULL DEFAULT FALSE
- created_at TIMESTAMPTZ NOT NULL DEFAULT now()
- updated_at TIMESTAMPTZ NOT NULL DEFAULT now()

### Notes

# Metadata Tables

These tables hold supporting metadata for the main records we're interested in.

## `topic`

### Fields

- id : SERIAL PRIMARY KEY
- topic : TEXT UNIQUE NOT NULL
- path : LTREE UNIQUE NOT NULL
- label : TEXT NOT NULL
- ordering : LTREE UNIQUE NOT NULL

## `region`

### Fields

m49 : CHARACTER(3) PRIMARY KEY
path : LTREE UNIQUE NOT NULL
name : TEXT NOT NULL

## `country`
- iso_alpha3 : CHARACTER(3) PRIMARY KEY
- region_id : CHARACTER(3) REFERENCES sdg.region (m49)
- income_group : TEXT
- name : TEXT NOT NULL

## `language`
- ietf_tag TEXT PRIMARY KEY
- name TEXT NOT NULL
- label TEXT NOT NULL

## `content_type`
- id SERIAL PRIMARY KEY
- name TEXT NOT NULL

# Associative Tables

These tables are used to manage the many-to-many relationships between other tables.