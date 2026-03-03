# Symfony vs Laravel: Repository vs Model

## Core Concept

### In Symfony:
- The Repository is the primary abstraction for querying
- Entities are persistence models
- Data access is handled via Doctrine repositories

### In Laravel:
- The Model (Eloquent) handles both:
  - Data representation
  - Query logic

This is a design philosophy difference.

---

## LinkedIn Post: Symfony vs Laravel: Repository vs Model

One subtle architectural difference:

In Symfony, we use a **Repository**.
In Laravel, we use a **Model**.

At first glance, they seem equivalent — but they're not.

### In Symfony (Doctrine ORM):
- **Entity** = Data structure
- **Repository** = Data access logic
- Clear separation of concerns

### In Laravel (Eloquent):
- **Model** = Data + Query Builder + Relationships
- Business logic often lives directly inside the model

This leads to different architectural tendencies.

### Symfony naturally encourages:
- Thinner entities
- Explicit data access layers
- More controlled query abstraction

### Laravel encourages:
- Active Record pattern
- Rapid development
- Rich, expressive models

## The Verdict

Neither is "better".

But if you're building:

- **Complex domains** → Repository pattern scales cleaner
- **Fast MVPs** → Eloquent is extremely productive

The real question isn't Symfony vs Laravel.

**It's: How much control over data abstraction does your system need?**

---

## Code Comparison

### Symfony

```php
$user = $userRepository->findByEmail($email);
```

### Laravel

```php
$user = User::where('email', $email)->first();
```
