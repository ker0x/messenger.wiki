# Persona API

To add a Persona

```php
$response = $messenger->persona()->add(PersonaSettings::create('John Mathew', 'https://facebook.com/john_image.jpg');)
```

To get a Persona

```php
$response = $messenger->persona()->get('<PERSONA_ID>');
```

To get all Persona

```php
$response = $messenger->persona()->getAll();
```

To delete a Persona

```php
$response = $messenger->persona()->delete('<PERSONA_ID>');
```