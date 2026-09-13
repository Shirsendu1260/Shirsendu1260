```php
<?php

class Developer
{
    public function __construct(
        public string $name,
        public string $role,
        public string $location,
        public array $stack,
        public array $tools
    ) {}
}

$shirsendu = new Developer(
    'Shirsendu Mali',
    'Backend / Full Stack Developer',
    'Kolkata, India',
    ['Laravel', 'Next.js', 'PHP', 'TypeScript', 'Node.js', 'MySQL', 'PostgreSQL', 'MongoDB'],
    ['Docker', 'Git', 'Postman', 'Swagger']
);

?>
```