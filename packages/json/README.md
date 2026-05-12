akro-json

JSON parser and serializer for Akro.

INSTALL:
  akro add json

USAGE:
  import json

  fn main {
    data := json.parse("{\"name\": \"Akro\"}")
    say data["name"]

    obj := { "version": "0.1.0" }
    say json.stringify(obj)
  }

STATUS: Coming in v0.2.0
