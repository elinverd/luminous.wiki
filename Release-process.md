# Hex.pm release 

First of all, we need to update the project version in the following files: 

- `mix.exs`
- `package.json`
- `assets/package.json`
- `README.md` (instructions on how to include library)

Run the following: 

- `cd assets && npm install`
- `mix assets.build`

Then, commit and push the changes. 

Finally, to publish the package to [`hex.pm`](https://hex.pm/packages/luminous): 

- `mix hex.publish`
