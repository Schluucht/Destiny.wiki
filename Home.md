Welcome to the Destiny wiki!

# What is Destiny?

Because sometimes you need to have set of data to extract statistics about champions, analyse phenomena or just test some stuff, Destiny provide you an easy way to collect League of legends data and store them in a database.

Written in python (2.7) Destiny is built to extract all data about ranked matches (https://developer.riotgames.com/api-methods/#match-v3/GET_getMatch). One particularity of Destiny live in treatment of data. Destiny do not take care about the player but rather about the champion. Data are group by champion. In other words you can know for example kda of Lucian's player in silver but not the kda of specific player, let's say Faker, on Lucian .