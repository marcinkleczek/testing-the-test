# CLAUDE.md - PHP Symfony 8 with Hotwire (Stimulus/Turbo)

## Project Overview

This is a **Symfony 8** application with **Hotwire** (Stimulus + Turbo) for building modern, reactive web applications with minimal JavaScript.

## Tech Stack

- **Backend**: PHP 8.3+ with Symfony 8
- **Frontend**: Hotwire (Stimulus.js + Turbo)
- **Asset Management**: AssetMapper or Webpack Encore
- **Database**: Doctrine ORM
- **Templates**: Twig

## Architecture Principles

### Symfony 8 Best Practices

1. **Follow Symfony conventions**:
   - Controllers in `src/Controller/`
   - Entities in `src/Entity/`
   - Repositories in `src/Repository/`
   - Services in `src/Service/`
   - Forms in `src/Form/`

2. **Use type declarations**:
   ```php
   public function index(Request $request): Response
   {
       // Always use strict types
   }
   ```

3. **Leverage attributes over YAML**:
   ```php
   #[Route('/articles', name: 'article_index')]
   #[IsGranted('ROLE_USER')]
   public function index(): Response
   ```

4. **Dependency Injection**:
   - Use constructor injection
   - Autowiring is enabled by default
   - Services are private by default

5. **Entity best practices**:
   ```php
   #[ORM\Entity(repositoryClass: ArticleRepository::class)]
   class Article
   {
       #[ORM\Id]
       #[ORM\GeneratedValue]
       #[ORM\Column]
       private ?int $id = null;
   }
   ```

### Hotwire Integration

#### Turbo (Turbo Drive, Frames, Streams)

1. **Turbo Drive**: Automatically enabled for all navigation
   - Makes every link and form submission AJAX-based
   - Preserves application state between page loads

2. **Turbo Frames**: Component-level updates
   ```twig
   {# templates/article/_form.html.twig #}
   <turbo-frame id="article-form">
       {{ form_start(form) }}
           {# form fields #}
       {{ form_end(form) }}
   </turbo-frame>
   ```

   ```php
   // Controller handling Turbo Frame requests
   #[Route('/articles/new', name: 'article_new')]
   public function new(Request $request): Response
   {
       // Form handling logic

       if ($form->isSubmitted() && $form->isValid()) {
           // Save entity

           // Redirect or return Turbo Stream
           return $this->redirectToRoute('article_show', ['id' => $article->getId()]);
       }

       return $this->render('article/new.html.twig', [
           'form' => $form,
       ]);
   }
   ```

3. **Turbo Streams**: Real-time DOM updates
   ```php
   use Symfony\UX\Turbo\TurboBundle;

   #[Route('/articles/{id}', name: 'article_delete', methods: ['DELETE'])]
   public function delete(Article $article, EntityManagerInterface $em): Response
   {
       $em->remove($article);
       $em->flush();

       // Send Turbo Stream response
       $stream = $this->renderBlockView('article/_stream.html.twig', 'remove', [
           'article' => $article,
       ]);

       return new Response($stream);
   }
   ```

   ```twig
   {# templates/article/_stream.html.twig #}
   {% block remove %}
       <turbo-stream action="remove" target="article_{{ article.id }}">
       </turbo-stream>
   {% endblock %}
   ```

#### Stimulus Controllers

1. **Controller structure**:
   ```javascript
   // assets/controllers/hello_controller.js
   import { Controller } from '@hotwired/stimulus';

   export default class extends Controller {
       static targets = ['name', 'output'];
       static values = {
           name: String,
       };

       connect() {
           console.log('Hello controller connected!');
       }

       greet() {
           this.outputTarget.textContent = `Hello, ${this.nameTarget.value}!`;
       }
   }
   ```

2. **Using in Twig**:
   ```twig
   <div data-controller="hello" data-hello-name-value="{{ user.name }}">
       <input data-hello-target="name" type="text">
       <button data-action="click->hello#greet">Greet</button>
       <span data-hello-target="output"></span>
   </div>
   ```

3. **Stimulus conventions**:
   - Use targets for DOM elements you need to reference
   - Use values for passing data from server to controller
   - Use actions for event handling
   - Keep controllers small and focused

## Project Structure

```
project/
├── assets/
│   ├── controllers/          # Stimulus controllers
│   │   └── hello_controller.js
│   ├── styles/               # CSS files
│   │   └── app.css
│   └── app.js                # Main JavaScript entry
├── config/
│   ├── packages/             # Bundle configurations
│   ├── routes/               # Routing configurations
│   └── services.yaml         # Service container config
├── migrations/               # Database migrations
├── src/
│   ├── Controller/           # Controllers
│   ├── Entity/               # Doctrine entities
│   ├── Form/                 # Form types
│   ├── Repository/           # Doctrine repositories
│   ├── Service/              # Business logic services
│   └── Kernel.php
├── templates/                # Twig templates
│   ├── base.html.twig
│   └── article/
│       ├── index.html.twig
│       └── _form.html.twig
├── tests/                    # PHPUnit tests
├── var/                      # Cache, logs
├── vendor/                   # Composer dependencies
├── composer.json
└── symfony.lock
```

## Common Commands

### Symfony CLI

```bash
# Start development server
symfony server:start

# Clear cache
php bin/console cache:clear

# Create entity
php bin/console make:entity

# Create controller
php bin/console make:controller

# Create form
php bin/console make:form

# Generate migration
php bin/console make:migration

# Run migrations
php bin/console doctrine:migrations:migrate

# Install dependencies
composer install

# Update dependencies
composer update
```

### Asset Management

```bash
# Install JavaScript dependencies
npm install

# Watch assets (if using Encore)
npm run watch

# Build assets for production
npm run build

# Import assets (if using AssetMapper)
php bin/console importmap:install
```

### Testing

```bash
# Run all tests
php bin/phpunit

# Run specific test
php bin/phpunit tests/Controller/ArticleControllerTest.php

# Code coverage
php bin/phpunit --coverage-html var/coverage
```

## Development Workflow

### 1. Creating a New Feature

1. **Create Entity**: `php bin/console make:entity Article`
2. **Create Migration**: `php bin/console make:migration`
3. **Run Migration**: `php bin/console doctrine:migrations:migrate`
4. **Create Controller**: `php bin/console make:controller ArticleController`
5. **Create Form**: `php bin/console make:form ArticleType`
6. **Create Templates**: Add Twig templates with Turbo Frames
7. **Add Stimulus Controllers**: For interactive elements

### 2. Turbo + Stimulus Pattern

```php
// Controller
#[Route('/articles', name: 'article_index')]
public function index(ArticleRepository $repo): Response
{
    return $this->render('article/index.html.twig', [
        'articles' => $repo->findAll(),
    ]);
}

#[Route('/articles/{id}/edit', name: 'article_edit')]
public function edit(Article $article, Request $request): Response
{
    $form = $this->createForm(ArticleType::class, $article);
    $form->handleRequest($request);

    if ($form->isSubmitted() && $form->isValid()) {
        $this->em->flush();

        // Return Turbo Stream for inline update
        return $this->render('article/_update_stream.html.twig', [
            'article' => $article,
        ]);
    }

    return $this->render('article/_form.html.twig', [
        'form' => $form,
        'article' => $article,
    ]);
}
```

```twig
{# templates/article/index.html.twig #}
{% extends 'base.html.twig' %}

{% block body %}
    <div id="articles">
        {% for article in articles %}
            {{ include('article/_item.html.twig', {article: article}) }}
        {% endfor %}
    </div>
{% endblock %}

{# templates/article/_item.html.twig #}
<turbo-frame id="article_{{ article.id }}">
    <div data-controller="article">
        <h3>{{ article.title }}</h3>
        <a href="{{ path('article_edit', {id: article.id}) }}">Edit</a>
    </div>
</turbo-frame>
```

## Code Style

- **PSR-12**: Follow PSR-12 coding standards
- **Type Hints**: Always use type hints for parameters and return types
- **Strict Types**: Declare `declare(strict_types=1);` at the top of files
- **Final Classes**: Use `final` for classes that shouldn't be extended
- **Named Arguments**: Use named arguments for better readability
- **Modern PHP**: Use PHP 8.3+ features (readonly properties, enums, etc.)

## Security

```php
// CSRF Protection (enabled by default)
{{ form_start(form) }}

// Authorization
#[IsGranted('ROLE_ADMIN')]
public function admin(): Response

// In templates
{% if is_granted('ROLE_ADMIN') %}
    <a href="#">Admin Panel</a>
{% endif %}

// Validation
use Symfony\Component\Validator\Constraints as Assert;

#[Assert\NotBlank]
#[Assert\Length(min: 3, max: 255)]
private string $title;
```

## Testing

### Controller Tests

```php
namespace App\Tests\Controller;

use Symfony\Bundle\FrameworkBundle\Test\WebTestCase;

class ArticleControllerTest extends WebTestCase
{
    public function testIndex(): void
    {
        $client = static::createClient();
        $client->request('GET', '/articles');

        $this->assertResponseIsSuccessful();
        $this->assertSelectorTextContains('h1', 'Articles');
    }
}
```

### Unit Tests

```php
namespace App\Tests\Service;

use PHPUnit\Framework\TestCase;

class ArticleServiceTest extends TestCase
{
    public function testCreateArticle(): void
    {
        // Test logic
    }
}
```

## Performance Optimization

1. **Doctrine Query Optimization**:
   - Use `SELECT` only needed fields
   - Eager load relationships to avoid N+1 queries
   - Use query result cache for expensive queries

2. **HTTP Caching**:
   ```php
   $response->setCache([
       'max_age' => 600,
       'public' => true,
   ]);
   ```

3. **Asset Optimization**:
   - Enable production mode for assets
   - Use CDN for static assets
   - Lazy load Stimulus controllers

## Debugging

```bash
# Debug routes
php bin/console debug:router

# Debug services
php bin/console debug:container

# Debug config
php bin/console debug:config framework

# Profile application
symfony server:log

# Dump variables in Twig
{{ dump(article) }}
```

## Useful Bundles

- **symfony/ux-turbo**: Turbo integration
- **symfony/stimulus-bundle**: Stimulus integration
- **symfony/webpack-encore-bundle** or **symfony/asset-mapper**: Asset management
- **symfony/security-bundle**: Authentication/Authorization
- **symfony/validator**: Validation
- **symfony/form**: Form handling
- **doctrine/doctrine-bundle**: ORM
- **symfony/mailer**: Email sending
- **symfony/messenger**: Message queue

## Resources

- [Symfony 8 Documentation](https://symfony.com/doc/current/index.html)
- [Hotwire Handbook](https://hotwired.dev/)
- [Stimulus Reference](https://stimulus.hotwired.dev/reference/controllers)
- [Turbo Reference](https://turbo.hotwired.dev/reference/drive)
- [Symfony UX](https://ux.symfony.com/)

## Common Patterns

### Flash Messages with Turbo

```php
$this->addFlash('success', 'Article created!');
```

```twig
{% for message in app.flashes('success') %}
    <div data-controller="flash" data-flash-auto-dismiss-value="true">
        {{ message }}
    </div>
{% endfor %}
```

### Modal Forms with Turbo

```twig
<turbo-frame id="modal" target="_top">
    {# Modal content loaded here #}
</turbo-frame>
```

### Lazy Loading with Turbo Frames

```twig
<turbo-frame id="lazy-content" src="{{ path('lazy_load_content') }}" loading="lazy">
    <p>Loading...</p>
</turbo-frame>
```

---

**Remember**: Keep JavaScript minimal - let Turbo handle page navigation and Stimulus handle interactions. The server should drive the UI state through HTML responses.
