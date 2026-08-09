# Universe Database

A PostgreSQL database modeling celestial objects — galaxies, stars, planets, moons, and comets — built as part of the [freeCodeCamp Relational Database certification](https://www.freecodecamp.org/learn/relational-database/) (Build a Celestial Bodies Database project).

## Overview

The database captures a hierarchy of astronomical objects, from galaxies down to the moons that orbit individual planets, plus a standalone table of comets. Foreign keys enforce the natural relationships:

```
galaxy ──< star ──< planet ──< moon        comet (standalone)
```

- Each **star** belongs to a galaxy
- Each **planet** orbits a star
- Each **moon** orbits a planet

## Schema

### `galaxy`
| Column | Type | Constraints |
|---|---|---|
| `galaxy_id` | `INTEGER` | Primary key, auto-increment |
| `name` | `VARCHAR(60)` | `NOT NULL`, `UNIQUE` |
| `galaxy_type` | `VARCHAR(30)` | `NOT NULL` |
| `age_in_millions_of_years` | `INTEGER` | |
| `has_life` | `BOOLEAN` | |
| `description` | `TEXT` | |

### `star`
| Column | Type | Constraints |
|---|---|---|
| `star_id` | `INTEGER` | Primary key, auto-increment |
| `name` | `VARCHAR(60)` | `NOT NULL`, `UNIQUE` |
| `galaxy_id` | `INTEGER` | `NOT NULL`, foreign key → `galaxy(galaxy_id)` |
| `age_in_millions_of_years` | `INTEGER` | |
| `is_spherical` | `BOOLEAN` | |
| `mass` | `NUMERIC(10,2)` | Solar masses |

### `planet`
| Column | Type | Constraints |
|---|---|---|
| `planet_id` | `INTEGER` | Primary key, auto-increment |
| `name` | `VARCHAR(60)` | `NOT NULL`, `UNIQUE` |
| `star_id` | `INTEGER` | `NOT NULL`, foreign key → `star(star_id)` |
| `has_life` | `BOOLEAN` | |
| `planet_type` | `VARCHAR(30)` | e.g. terrestrial, gas giant, ice giant |
| `distance_from_earth` | `NUMERIC(12,2)` | Light-years |

### `moon`
| Column | Type | Constraints |
|---|---|---|
| `moon_id` | `INTEGER` | Primary key, auto-increment |
| `name` | `VARCHAR(60)` | `NOT NULL`, `UNIQUE` |
| `planet_id` | `INTEGER` | `NOT NULL`, foreign key → `planet(planet_id)` |
| `is_spherical` | `BOOLEAN` | |
| `radius_in_km` | `INTEGER` | |
| `description` | `TEXT` | |

### `comet`
| Column | Type | Constraints |
|---|---|---|
| `comet_id` | `INTEGER` | Primary key, auto-increment |
| `name` | `VARCHAR(60)` | `NOT NULL`, `UNIQUE` |
| `orbital_period_years` | `NUMERIC(8,2)` | |

## Sample Data

- **6 galaxies** — Milky Way, Andromeda, Triangulum, Sombrero, Whirlpool, Cartwheel
- **6 stars** — Sun, Sirius, Betelgeuse, Proxima Centauri, Vega, and Alpheratz (in Andromeda)
- **12 planets** — all 8 Solar System planets plus 4 exoplanets (Proxima b, Sirius b1, Vega b, Betelgeuse b)
- **20 moons** — including Luna, the Galilean moons of Jupiter, Saturn's major moons, the five major moons of Uranus, and Triton
- **3 comets** — Halley, Hale-Bopp, Hyakutake

## Getting Started

### Prerequisites
- PostgreSQL 12+

### Restore the database

```bash
psql -U postgres < universe.sql
```

The dump creates the `universe` database, all tables, constraints, and data.

### Example queries

```sql
-- All moons of Saturn
SELECT m.name, m.radius_in_km
FROM moon m
JOIN planet p ON m.planet_id = p.planet_id
WHERE p.name = 'Saturn';

-- Planets per star
SELECT s.name AS star, COUNT(p.planet_id) AS planets
FROM star s
LEFT JOIN planet p ON p.star_id = s.star_id
GROUP BY s.name
ORDER BY planets DESC;

-- Stars grouped by galaxy
SELECT g.name AS galaxy, s.name AS star, s.mass
FROM galaxy g
JOIN star s ON s.galaxy_id = g.galaxy_id
ORDER BY g.name, s.mass DESC;
```

## Project Requirements Met

- Five tables, each with a primary key that auto-increments
- Each table has a `name` column with a `UNIQUE` constraint
- Foreign keys linking moon → planet → star → galaxy
- At least two `NOT NULL` columns per table
- Uses `INTEGER`, `NUMERIC`, `TEXT`, `VARCHAR`, and `BOOLEAN` data types
- Minimum row counts: 6 galaxies, 6 stars, 12 planets, 20 moons

## License

Built for educational purposes as part of the freeCodeCamp curriculum.
