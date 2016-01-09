##9-Jan-2016
### senthil
```
CREATE TABLE `kartconn_expressaffair`.`entity_counts` (
  `id` INTEGER UNSIGNED NOT NULL AUTO_INCREMENT,
  `events` INTEGER UNSIGNED,
  `activities` INTEGER UNSIGNED,
  `packages` INTEGER UNSIGNED,
  `locations` INTEGER UNSIGNED,
  `services` INTEGER UNSIGNED,
  `partners` INTEGER UNSIGNED,
  `contact us` INTEGER UNSIGNED,
  PRIMARY KEY (`id`)
)
ENGINE = InnoDB;

insert into entity_counts (events) select count(*) from events;
update entity_counts set activities=(select count(*) from rituals);
update entity_counts set packages=(select count(*) from catalog_value cv,catalog_master cm where cm.id=cv.catalogmaster_id and cm.name='Service Category');
update entity_counts set locations=(SELECT count(distinct(location_id)) FROM v_service_location );
update entity_counts set services=(select count(*) from catalog_value cv,catalog_master cm where cm.id=cv.catalogmaster_id and cm.name='services');
update entity_counts set partners=(SELECT count(*) FROM vendor );
```