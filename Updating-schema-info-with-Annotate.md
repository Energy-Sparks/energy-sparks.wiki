Note: the following now happens automatically, but can be run manually if needed.

After changing the schema with a migration, the model class should be updated with schema info using the "annotate" gem:

    bundle exec annotate --models

(Full details at https://github.com/ctran/annotate_models)
