# SpringBoot with MyBatis Sample Web Application

## Query for Table User
CREATE TABLE tb_user
(
  userid serial NOT NULL,
  username character varying(100) NOT NULL,
  password character varying(255) NOT NULL,
  email character varying(255),
  CONSTRAINT tb_user_pkey PRIMARY KEY (userid),
  CONSTRAINT tb_user_username_key UNIQUE (username)
)

## Query for Table Person
CREATE TABLE tb_person
(
  personid serial NOT NULL,
  firstname character varying(100) NOT NULL,
  lastname character varying(255) NOT NULL,
  occupation character varying(255),
  CONSTRAINT tb_person_pkey PRIMARY KEY (personid)
)
