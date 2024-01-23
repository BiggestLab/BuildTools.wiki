# Removing database dependencies from Phoenix live view projects

This assumes you've generate a phoenix project without the ```--no-ecto``` option. Otherwise if you are looking to build a project without ecto then just add that option to ```mix phx.new```

1. Comment out or delete the database configurations in config/dev.exs: 
```
# config :my_app, MyApp.Repo,
#   username: "",
#   password: "",
#   hostname: "localhost",
#   database: "",
#   stacktrace: true,
#   show_sensitive_data_on_connection_error: true,
#   pool_size: 10
```
2. In lib/my_app/application.ex comment out or delete the line MyApp.Repo which would initialize the Repo
```
 def start(_type, _args) do
    children = [
      # Start the Telemetry supervisor
      MyAppWeb.Telemetry,
      # Start the Ecto repository
      # MyApp.Repo, <---------------------------------------- This line 
      # Start the PubSub system
```
# Removing database dependencies from Phoenix live view projects tests

Now we're going to do the same thing for tests.

1. In config/test.exs comment out or delete the database configurations: 
```
# config :my_app, MyApp.Repo,
#   username: "postgres",
#   password: "postgres",
#   hostname: "localhost",
#   database: "my_app_test#{System.get_env("MIX_TEST_PARTITION")}",
#   pool: Ecto.Adapters.SQL.Sandbox,
#   pool_size: 10
```

2. Do the same for test/support/conn_case.ex on this line: 
```
  setup tags do
    # MyApp.DataCase.setup_sandbox(tags) <-------
  ...
```

3. And the same in test/test_helper.exs: 
```
# Ecto.Adapters.SQL.Sandbox.mode(MyApp.Repo, :manual)
```

4. And finally the same in config/config.exs: 
```
# config :my_app,
#   ecto_repos: [MyApp.Repo]
```

Now when you run ```mix test``` it should work without having to setup the database. There will be a warning at the beginning of the test but you can ignore it.

