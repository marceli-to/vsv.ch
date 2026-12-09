# vsv.ch

## Antlers
- Modifier params use parentheses: `{{ value | modifier("param") }}`, not `modifier:'param'`.
- Array fields as a string: loop, `{{ type }}{{ value }}{{ if !last }},{{ /if }}{{ /type }}`. `join`/`implode`/`list` misbehave with array fields in data attributes.

## Translations
- German is the default and the key: `{{ "Deutscher Text" | trans }}`, French in `lang/fr.json`. Never `{{ if site:short_locale == 'fr' }}` inline.
