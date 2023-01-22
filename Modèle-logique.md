Ici est exprimé le modèle logique, qui indique les tables qui devront être créées dans la base de données. 

# Table "person" 
person(pk.person, person_name, gender, native_country)

Person takes part to "Exploration period"

# Table death
death(year, fk.person, fk.place)
 
Death takes life away from "person"
Death is located at "geographical place"

# Table birth 
birth (year, fk.person, fk.place)

Birth gives life to "person"
Birth is located at "geographical place"

# Table pursuit
pursuit (label, definition, begin_date, end_date, fk.person, fk.exploration_period, fk.place)

pursuit is pursuit of "exploration period"
Pursuit is pursuit by "person"
Pursuit is located at "geographical place" 

# Table exploration period
exploration period (pk.exploration_period, name, definition, fk.person)

# Table geographical place. 
geographical place (pk.place, name, country, continent, region)


