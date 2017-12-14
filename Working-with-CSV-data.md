In this tutorial we describe you how you can import your CSV data into a Phovea application and what the different types of CSV data are.

## Preperation

1. Create a new `data` directory in your phovea application directory
2. Create a new `my_phovea_app/data/index.json`, that will contain an array of metadata for the CSV files

Below we distinguish between different data types: [Table](#table), [Matrix](#matrix), and [Stratification](#stratification).

## Table

A table contains multiple columns with different data types in one CSV file (e.g., user name, age, ...)

Place this `users.csv` in your data directory:

```csv
id, username, age
0, User A, 18
1, User B, 54
2, User C, 47
3, User D, 27
4, User E, 58
5, User F, 29
6, User G, 68
7, User H, 34
8, User I, 21
9, User J, 94
```

---
**Heads up!**

Phovea requires an `id` column as first column for this data type! 

---

Now we have to register this file in the `index.json` and add some metadata.

```json
[
  {
    "name": "users",
    "description": "data about our users",
    "path": "users.csv",
    "separator": ",",
    "type": "table",
    "size": [10, 3],
    "idtype": "Users",
    "columns": [
      {
        "name": "username",
        "value": {
          "type": "string"
        }
      },
      {
        "name": "age",
        "value": {
          "type": "int",
          "range": [0, 100]
        }
      }
    ]
  }
]
```

For this example we assume that the `index.json` and the `users.csv` are stored in the same `data` directory. Otherwise you can adapt the path to the CSV file. Make sure to add an `idtype` and the `size` of the table. Each column contains of a name that is used for later reference, and a value type (i.e., `string`, `int`, `real`).

---
**Heads up!**

After changing the source data or the `index.json` you have to restart the Phovea server using `docker-compose restart api` from the workspace or project directory.

---

You can access the data now directly from the Phovea REST API.

**Dataset**

* `/api/dataset/` returns the metadata of all available datasets including an automatically generated `id`
* `/api/dataset/<dataset_id>` and `/api/dataset/table/<dataset_id>/data` return the formatted data for the given dataset id
* `/api/dataset/table/<dataset_id>` returns the metadata for the given dataset id
* `/api/dataset/table/<dataset_id>/rows` returns a list of all row ids from the dataset
* `/api/dataset/table/<dataset_id>/rowIds` returns the ids in the Phovea range format (e.g., `(0:10)`)
* `/api/dataset/table/<dataset_id>/raw` returns the JSON data for the given dataset id
* `/api/dataset/table/<dataset_id>/col/<column_name>` returns the data for a column of the given dataset id

**Views**

* `/table/<dataset_id>/view/<view_name>` returns the metadata of the view
* `/table/<dataset_id>/view/<view_name>/raw` returns the JSON data for the given view of the dataset
* `/table/<dataset_id>/view/<view_name>/rows` returns a list of all row ids found for the view of the dataset
* `/table/<dataset_id>/view/<view_name>/rowIds` returns the ids in the Phovea range format (e.g., `(0:10)`) for the view of the dataset

**TODO** Explain how to define the view in the `index.json`.


## Matrix




## Stratification


