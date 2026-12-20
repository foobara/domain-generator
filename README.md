# Foobara::DomainGenerator

`foobara-domain-generator` generates Foobara domains.

## Installation

Add `foobara-domain-generator` to your Gemfile or .gemspec file and `bundle install`.

Or even just `gem install foobara-domain-generator` if playing with it directly.

## Usage

You can use the gem to generate a Foobara domain, with or without an organization.

### Domain

Passing only `--name` generates a domain. The command below will therefore create a `SomeDomain` domain:

```sh
foob g domain -n SomeDomain
```

### Organization

You can include the organization in the name to namespace the domain under it. This creates `SomeDomain` inside the `SomeOrg` module:

```sh
foob g domain -n SomeOrg::SomeDomain
```

You can also pass the organization with `-o` (`--organization-name`) instead. This creates `OtherDomain` inside the `OtherOrg` module:

```sh
foob g domain -n OtherDomain -o OtherOrg
```

### Full module name

You can pass `--full-module-name` to give the complete module name explicitly:

```sh
foob g domain -n ThirdDomain -o ThirdOrg --full-module-name ThirdOrg::ThirdDomain
```

## Contributing

Bug reports and pull requests are welcome on GitHub
at [foobara/domain-generator](https://github.com/foobara/domain-generator)

To work on an existing issue or submit a Pull Request:

1. Fork the repository and clone it onto your local machine
2. Run `bundle install` to install dependencies
3. Run `rake` to ensure that everything works before making any changes
4. Implement your changes
5. Re-run `rake` to make sure that all tests and RuboCop pass
6. Commit your changes, push to GitHub and open a pull request for review

## License

This project is licensed under your choice of the Apache-2.0 license or the MIT license.
See [LICENSE.txt](LICENSE.txt) for more info about licensing.
