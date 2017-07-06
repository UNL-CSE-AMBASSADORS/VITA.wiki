Tabs or Spaces? Tabs.

## MySQL
* MySQL keywords should be **capitalized** for improved readability
* Table names are **singular** and **UpperCamelCase**
* Field names are **lowerCamelCase**
* Each table always has a primary key that is the name of the table plus "Id"  
  (Note:  "Id" is treated as one word with regard to casing, so "id" and "Id" are acceptable, but not "ID")
* When  implementing  a  foreign  key  reference,  the  foreign  key  adopts  the same name as the primary key it references
* Declare  all  foreign  key  references  at  the  bottom  of  the  table  create  command
* Explicitly declare non-nullable fields
* In general, avoid sub-queries and opt for a joiner query
* Avoid * in a query; explicitly declare the returned fields in the query
* Use the TableName.fieldName syntax in all queries involving more than one table (aliases may be used to shorten the query and improve readability)
* Alias table names are **UpperCamelCase**
* Insert a line break before each keyword in a query, creating a hanging indent
* Pad the end of each transaction with one line break

``` SQL
/* =====  Recommended  =====  */
DROP  TABLE IF  EXISTS  WildAnimal;
CREATE  TABLE  WildAnimal {
  wildAnimalId  INTEGER  PRIMARY  KEY  AUTO_INCREMENT NOT  NULL;
  kingdom  VARCHAR (255)  NOT  NULL;
  phylum  VARCHAR (255)  NOT  NULL;
  speciesId  INTEGER  NOT  NULL;
  FOREIGN  KEY (speciesId) REFERENCES Species(speciesId);
};

SELECT  WildAnimal.wildAnimalId, Species.name
  FROM  WildAnimal
  JOIN  Species sp
  ON  WildAnimal.speciesId = sp.speciesId;


/* =====  Not  Recommended  =====  */
drop  table if  exists  wild_Animal;
CREATE  Table  wild_Animal {
  ID  integer  PRIMARY  Key  AUTO_INCREMENT  NOT  NULL;
  species  INTEGER  NOT  NULL;
  FOREIGN  KEY (species) REFERENCES Species(speciesId);
  Kingdom  varchar (255);
  Phylum  VARCHAR (255);
};
SELECT * FROM
wild_Animal JOIN  Species
ON  species
= Species.speciesId;
```


## HTML
* Always include the !DOCTYPE html tag at the top of the page (the current standard is HTML5 which does not require a link to the w3c standard in the tag)
* Whenever possible, use the HTTPS protocol for sourcing images and other assets in a tag
* All html tags are lowercase and class and id names are snake case

### Responsive Design
For breakpoints, we are using 600px and 960px.  
* Similar to bootstrap, we are developing with a mobile-first mindset for breakpoints. Therefore, default styling is for screens less than 600px. These will primarily me mobile devices like phones and some small tablets; therefore, buttons, links and menus should be larger in order to be pressed with a finger.  
* The other breakpoint is 960px. This breakpoint is for large screens, so that we can keep our content together.