# pangea-porkbun

Porkbun provider resources for the Pangea infrastructure DSL. All resource
code is **auto-generated** by `pangea-forge` via `terraform-schema-importer`.

## Structure

```
lib/
  pangea-porkbun.rb                         # Entry point (generated — requires all resources)
  pangea-porkbun/version.rb                 # Version constant (manual)
  pangea/
    resources/
      porkbun.rb                            # Aggregator module (generated)
      porkbun_dns_record/                   # DNS record CRUD
        types.rb                            # Dry::Struct attributes
        resource.rb                         # ResourceBuilder DSL
      porkbun_dnssec_record/                # DNSSEC record CRUD
      porkbun_nameservers/                  # Authoritative nameserver config
      porkbun_url_forward/                  # URL forwarding rules
spec/
  resources/                                # RSpec stubs (generated)
profiles/                                   # InSpec compliance profiles (generated)
```

## Resources

- **4 resources:** dns_record, dnssec_record, nameservers, url_forward
- **4 data sources:** domain, domains, nameservers, ssl

## Key Resource: porkbun_nameservers

Delegates a domain's authoritative nameservers. Primary use case:
point Porkbun-registered domains at Route53 nameservers.

```ruby
synth.extend(Pangea::Resources::Porkbun)
porkbun_nameservers(:delegation, {
  domain: 'pleme.lol',
  nameservers: zone.ref(:name_servers),
})
```

## Regeneration

```sh
terraform-schema-importer generate \
  --schema schema.json \
  --provider "registry.terraform.io/marcfrederick/porkbun" \
  --provider-name porkbun \
  --output-dir .
```

## Dependencies

- pangea-core ~> 0.2
- terraform-synthesizer ~> 0.0.28
- dry-types ~> 1.7, dry-struct ~> 1.6
