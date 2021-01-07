# Monsterfork-specific Mastodon rails commands

make sure bundle is updated and ruby is also updated.

These commands assume the environment is production. Change it to the environment you're using.

## To re-announce your instance actor to all allow-listed instances:
$ RAILS_ENV=production bundle exec rails monsterfork:announce_instance_actor

## To re-download the allow-listed application actors (instance actors, relays, etc.) your server knows about:
$ RAILS_ENV=production bundle exec rails monsterfork:refresh_application_actors