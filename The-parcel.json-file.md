# The parcel.json file

The primary metadata file for a parcel is parcel.json. While all the other files are optional, this one must exist for a parcel to be a parcel.

## A parcel.json Example

```json
{
  "name": "foo",
  "version": "1.0.0",
  "setActiveSymlink": true,
  "provides": [
  ]
  "scripts": {
    "defines": "foo_env.sh"
  }
  "packages": {
  }
  "components": {
  }
  "users": {
  }
  "groups": [
  ]
}
```