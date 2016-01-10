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


Prabhakar


CREATE TABLE `event_status` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `coordinator_id` int(11) DEFAULT NULL,
  `event_id` int(11) DEFAULT NULL,
  `event_start_date` date DEFAULT NULL,
  `event_end_date` date DEFAULT NULL,
  `event_amount` int(11) DEFAULT NULL,
  `event_discount_amt` int(11) DEFAULT NULL,
  `event_status` int(11) DEFAULT NULL,
  `event_description` text,
  `activity_status` int(11) DEFAULT NULL,
  `activity_description` text,
  `is_event_cancelled` tinyint(1) DEFAULT NULL,
  `event_cancel_reason` text,
  `event_cancelled_date` date DEFAULT NULL,
  `is_event_finished` tinyint(1) DEFAULT NULL,
  `is_coord_available` tinyint(1) DEFAULT NULL,
  `comission_amt` int(11) DEFAULT NULL,
  `activity_status_id` int(11) DEFAULT NULL,
  `booking_id` int(11) DEFAULT NULL,
  KEY `id` (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=12 DEFAULT CHARSET=latin1


CREATE TABLE `event_status_catalog` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `status` int(11) DEFAULT NULL,
  `description` varchar(30) DEFAULT NULL,
  `parent_id` int(11) DEFAULT NULL,
  `is_disabled` decimal(10,0) DEFAULT NULL,
  KEY `id` (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=5 DEFAULT CHARSET=latin1


ALTER TABLE users ADD address varchar(300);
alter table users add city int(11);
alter table users add state int(11);
alter table bookings add location_id int(11);
alter table bookings add coordinator_id int(11);

