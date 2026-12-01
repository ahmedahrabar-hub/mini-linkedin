
# Mini LinkedIn — Laravel REST API

REST API for a recruitment platform that connects candidates and recruiters.

## Technologies
- Laravel 13
- PHP 8.4
- MySQL 8
- Docker
- JWT Authentication

## Requirements
- Docker Desktop
- Composer
- PHP 8.4

## Installation

1. Clone the project
git clone https://github.com/ahmedahrabar-hub/mini-linkedin.git
cd mini-linkedin

2. Copy the .env file
cp .env.example .env

3. Start Docker
docker-compose up --build

4. Run the migrations and seeders
docker exec -it mini-linkedin-app php artisan migrate:fresh --seed

5. Generate the JWT secret
docker exec -it mini-linkedin-app php artisan jwt:secret

## Roles
- **candidat** (candidate) → create a profile, add skills, apply to job offers
- **recruteur** (recruiter) → publish job offers, manage applications
- **admin** → supervise users and job offers

## API routes

### Authentication
| Method | URL | Description |
|---------|-----|-------------|
| POST | /api/auth/register | Register |
| POST | /api/auth/login | Log in |
| GET | /api/auth/me | Current user |
| POST | /api/auth/logout | Log out |

### Profile (candidate)
| Method | URL | Description |
|---------|-----|-------------|
| POST | /api/profil | Create profile |
| GET | /api/profil | View profile |
| PUT | /api/profil | Update profile |
| POST | /api/profil/competences | Add a skill |
| DELETE | /api/profil/competences/{id} | Remove a skill |

### Job offers
| Method | URL | Description |
|---------|-----|-------------|
| GET | /api/offres | List job offers |
| GET | /api/offres/{id} | Job offer details |
| POST | /api/offres | Create a job offer (recruiter) |
| PUT | /api/offres/{id} | Update a job offer (recruiter) |
| DELETE | /api/offres/{id} | Delete a job offer (recruiter) |

### Applications
| Method | URL | Description |
|---------|-----|-------------|
| POST | /api/offres/{id}/candidater | Apply to an offer |
| GET | /api/mes-candidatures | My applications |
| GET | /api/offres/{id}/candidatures | Applications received |
| PATCH | /api/candidatures/{id}/statut | Change application status |

### Administration
| Method | URL | Description |
|---------|-----|-------------|
| GET | /api/admin/users | List users |
| DELETE | /api/admin/users/{id} | Delete a user |
| PATCH | /api/admin/offres/{id} | Enable/disable a job offer |

## Code walkthrough

### Factories & Faker

The factories use the **Faker** library to generate realistic test data automatically.

#### UserFactory
```php
public function definition(): array
{
    return [
        'name' => fake()->name(),        // Random name, e.g. "John Doe"
        'email' => fake()->unique()->safeEmail(), // Unique email, e.g. "john@example.com"
        'password' => Hash::make('password'),     // Hashed password
        'role' => 'candidat',                     // Default role
    ];
}

// Recruiter state — only changes the role
public function recruteur(): static
{
    return $this->state(fn (array $attributes) => [
        'role' => 'recruteur',
    ]);
}
```

#### ProfilFactory
```php
public function definition(): array
{
    return [
        'titre' => fake()->jobTitle(),      // Job title, e.g. "Software Engineer"
        'bio' => fake()->paragraph(),       // Random paragraph of text
        'localisation' => fake()->city(),   // Random city, e.g. "Paris"
        'disponible' => fake()->boolean(),  // Random true or false
    ];
}
```

#### CompetenceFactory
```php
$competences = ['PHP', 'Laravel', 'Python', ...]; // Predefined list
$categories = ['Backend', 'Frontend', ...];

return [
    'nom' => fake()->randomElement($competences), // Picks a random element
    'categorie' => fake()->randomElement($categories),
];
```

#### OffreFactory
```php
return [
    'titre' => fake()->jobTitle(),
    'description' => fake()->paragraphs(3, true), // 3 paragraphs as one string
    'localisation' => fake()->city(),
    'type' => fake()->randomElement(['CDI', 'CDD', 'stage']), // Random choice
    'actif' => true,
];
```

### Seeder

The seeder creates structured test data:

```php
// 1. Create 15 skills
$competences = Competence::factory(15)->create();

// 2. Create 2 admins
User::factory(2)->admin()->create();

// 3. Create 5 recruiters with 2–3 job offers each
User::factory(5)->recruteur()->create()->each(function ($recruteur) {
    Offre::factory(rand(2, 3))->create([ // rand(2,3) = random number between 2 and 3
        'user_id' => $recruteur->id,
    ]);
});

// 4. Create 10 candidates with a profile and skills
User::factory(10)->create()->each(function ($candidat) use ($competences) {
    $profil = Profil::factory()->create(['user_id' => $candidat->id]);
    
    // Attach 3 random skills with a level
    $niveaux = ['débutant', 'intermédiaire', 'expert'];
    $competencesAleatoires = $competences->random(3); // Picks 3 random skills
    foreach ($competencesAleatoires as $competence) {
        $profil->competences()->attach($competence->id, [
            'niveau' => $niveaux[array_rand($niveaux)] // array_rand = random index
        ]);
    }
});
```

### Eloquent relationships

```php
// A User has one Profile (hasOne)
public function profil() {
    return $this->hasOne(Profil::class);
}

// A Profile has many Skills through a pivot table (belongsToMany)
public function competences() {
    return $this->belongsToMany(Competence::class, 'profil_competence')
                ->withPivot('niveau'); // includes the "niveau" (level) column of the pivot table
}

// A job offer belongs to a User/Recruiter (belongsTo)
public function recruteur() {
    return $this->belongsTo(User::class, 'user_id');
}
```

### Events & Listeners

```php
// Fire an event
event(new CandidatureDeposee($candidature));

// The listener reacts automatically
public function handle(CandidatureDeposee $event): void
{
    $message = sprintf(
        '[%s] Candidature déposée - Candidat: %s - Offre: %s',
        now()->format('Y-m-d H:i:s'), // Current date and time
        $candidature->profil->user->name,
        $candidature->offre->titre
    );
    Log::channel('candidatures')->info($message); // Writes to candidatures.log
}
```

### CheckRole middleware

```php
public function handle(Request $request, Closure $next, string ...$roles)
{
    $user = Auth::guard('api')->user();
    
    // Checks whether the user's role is in the list of allowed roles
    if (!$user || !in_array($user->role, $roles)) {
        return response()->json(['message' => 'Accès refusé'], 403);
    }
    
    return $next($request); // Continues to the controller
}
```

## Postman collection
The Postman collection is available in the `Postman/` folder.

> **Note:** The JSON files were accidentally overwritten.  
> Screenshots of each request scenario have been provided as a replacement.
