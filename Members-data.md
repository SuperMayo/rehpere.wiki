# File
The database can be found in 
```
_data/members.yml
```

# General information

* There is a single file for all members.
* If you want to have member data on multiple languages, just copy paste and change the `lang` value.
* Be sure to indent everything properly !

# Keys

| Key | Mandatory | Value |
|-----|-----------|-------|
| `name` | YES | Name |
| `surname` | YES | Surname |
| `flatname` | YES | A person identifier that must stay the same accrosse every reference of this person on the database. It is used to link bibliography, courses, personnal pages. Only lowercase and hyphen `-` are admitted. No spaces, no accents !! |
| `picture` | YES | Name of the profil picture with extension. The picture must be in the foler `assets/img/people`. Example: `"name-surname.jpg"`|
| `lang` | YES |  `en` or `fr`|
| `status` | YES | Post doc, professor, etc. Needed for personnal page|
| `institution` | YES | What institution are you working in/for ? |
| `themes` | NO | YAML list of research themes |
| `themes` | NO | YAML list of related authors |
| `external`| NO | List with two items. See [External links](#user-content-external-links)
 

## External Links

