_This page is primarily for the maintainers of this repository._

To publish the new version of the delivery-sdk-ruby gem, follow these steps:
1. Increase version in `/lib/delivery/version.rb`
    * Follow the [Semantic versioning system](https://semver.org)
2. Create a pull request with the change
3. After the pull request is merged to the `master` branch, [Create a new release](https://github.com/Kentico/delivery-sdk-ruby/releases/new)
    * **Use tag syntax as is recommended**
    * **Use same version as it is in `version.rb` file**
4. _After the successful release a new (GH Actions) build is performed and since the last commit is tagged - new version is published automatically_