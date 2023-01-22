Ici est exprimé le modèle logique, qui indique les tables qui devront être créées dans la base de données. 

# Table "person" 
person(pk.person, person_name, gender, native_country)


# Table death
death(year, fk.person, fk.place)


# Table birth 
birth (year, fk.person, fk.place)


# Table pursuit
pursuit (label, definition, begin_date, end_date, fk.person, fk.exploration_period, fk.place)


# Table exploration period
exploration period (pk.exploration_period, name, definition, fk.person)

# Table geographical place. 
geographical place (pk.place, name, country, continent, region)


