# Envy for Elixir

This fork contains version 1.1.1 of [Blake Williams's Envy](https://github.com/BlakeWilliams/envy). It reads local configuration into the process environment. The [implementation](lib/envy.ex) and [tests](test/envy_test.exs) are small enough to read together.

## Which value wins?

Suppose `.env` contains `region=local` and `.env.test` contains `region=fixture`. In the test Mix environment, the following returns `"fixture"`.

```elixir
Envy.auto_load()
System.get_env("REGION")
```

The loader reads `.env` first, then the file for `Mix.env`. It skips missing files, uppercases keys and writes each value with `System.put_env`. Later definitions can overwrite existing environment variables.

To choose files explicitly, call `Envy.load([".env", ".env.local"])`. A hash starts a comment outside double quotes. For example, `tag="#demo"` preserves the hash. Keep files containing credentials out of version control.

## Original Mix setup

The upstream package declaration is `{:envy, "~> 1.1.1"}` in the dependencies of `mix.exs`. To load files during application startup, call `Envy.auto_load()` in the appropriate development or test branch. If configuration was evaluated earlier, the historical `Envy.reload_config()` helper reads `config/config.exs` again using `Mix.Config`.

This snapshot targets an older Elixir and Mix API. See [mix.exs](mix.exs) for the original constraints and [LICENSE](LICENSE) for the MIT terms.
