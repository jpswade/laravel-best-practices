# Architecture Additions

Architectural and naming defaults that Boost does not cover. Boost's `architecture.md`, `controllers.md`, `jobs.md`, and `queues.md` describe *what to do* with each class; this file is about *how to size and name them*.

## Separate delivery, integration, and business decisions

MVC separates input handling, presentation, and the application's model of its
domain. It does not mean that all business logic belongs in controllers, nor
that every rule must live on an Eloquent model. Moving controller code into a
large `Service` class does not establish separation of concerns.

Use the project's existing structure to give each responsibility a clear owner:

- Controllers, commands and jobs translate input and invoke a use case.
- Views and presenters turn results into a representation for the user.
- Application actions or services coordinate a use case and its side effects.
- Domain objects or focused decision classes own business rules and valid state
  transitions. An existing model method is often sufficient.
- Provider adapters translate external responses into application concepts.
- Shared infrastructure provides technical capabilities without owning the
  business rules of the features that use it.

These are responsibilities, not a requirement for five new classes or folders.
Keep related behaviour together; separate code when it changes for different
reasons. The same boundaries matter outside MVC, including queue workers and CLI
applications.

## Keep components within their responsibility boundary

A component should know only what it needs to fulfil its own responsibility.
Shared mechanisms must not embed business rules specific to the businesses,
providers or workflows that use them. Keep decisions with the layer that owns
their meaning, and pass the resulting inputs or capabilities across an explicit
boundary.

Separate **policy** (what should happen and why) from **mechanism** (how an
operation is performed). Domain objects own business rules, application code
coordinates them, adapters translate external conventions, and infrastructure
performs technical operations. Use these responsibilities within the existing
design; they do not require a new class or interface for every operation.

For example:

- A mail transport delivers a message; it does not decide refund eligibility.
- A storage client deletes an object; it does not decide document retention.
- An HTTP proxy forwards a request; it does not recognise providers or interpret
  their responses as business outcomes.

Infrastructure may accept addresses, paths, request data and technical options
as inputs. It may use explicit identity, configuration or context to enforce
technical controls such as tenant isolation, credential selection and configured
rate limits. It must not infer consumer-specific business policy from those
values or hardcode business exceptions for named consumers. Select business
behaviour outside the shared component, using the project's existing composition
mechanism.

Moving misplaced logic into a private method, lookup table or strategy selected
by the same component does not fix the boundary. Move the decision to its owner.
Ask during review: **would a new consumer or a changed business rule require
editing this shared mechanism?** If so, check for leaked responsibility. Changes
to the mechanism's own technical contract remain legitimate reasons to edit it.

## Name compound decisions and put them with their owner

A compound condition is not inherently a SOLID violation. Investigate when it
combines unrelated responsibilities, exposes another object's internal state, or when the
same decision appears in several callers. Before adding another branch, identify
the business question and the object responsible for answering it.

For example, a controller should not need to know every condition that makes an
order eligible for cancellation:

```php
if ($order->status === 'pending'
    && $order->shipped_at === null
    && $order->cancelled_at === null) {
    // Existing cancellation action.
}
```

Give that decision a name on the existing `Order` model:

```php
public function canBeCancelled(): bool
{
    return $this->status === 'pending'
        && $this->shipped_at === null
        && $this->cancelled_at === null;
}
```

The caller can now ask the business question directly:

```php
if ($order->canBeCancelled()) {
    // Existing cancellation action.
}
```

These eligibility conditions are illustrative, not a universal order policy.
Preserve the actual application's checks and cancellation behaviour. Enforce
eligibility at the operation that changes state so other entry points cannot
bypass it; keep user authorisation separate from order eligibility. Merely hiding
the condition in a private controller method improves readability but leaves
ownership unchanged. No extra class is needed for this example.

For external integrations, provider-specific interpretation belongs in the
provider adapter, outside generic infrastructure. The same HTTP status from two
providers need not have the same business meaning; each adapter supplies the
appropriate application outcome. Reuse existing enums or constants for closed
sets of outcomes; changing strings into enums alone does not fix responsibility.

Use a private named method when the rule already belongs to the current class.
Extract a focused class when the decision has an independent reason to change,
is shared, or cannot be tested without unrelated infrastructure. Use provider
strategies when actual varying behaviour warrants them; a single exception does
not justify an interface, factory and strategy registry.

## Refactor one behaviour at a time

Before moving an existing rule, capture its observable behaviour. For the example
above, verify an eligible order and cases where the status is not pending,
the order has shipped, or it is already cancelled. Assert the resulting action or state as well as the
decision, including that non-matching cases retain their existing behaviour.
Test through public behaviour rather than exposing private methods for tests.

Move one decision and its callers together, keeping response translation,
decision-making and side effects distinguishable. Preserve ordering, transaction
boundaries and retry behaviour. Do not spread a duplicated rule across old and
new paths or turn a local cleanup into a rewrite. Where broader replacement is
needed, migrate a working vertical slice at a time behind an existing boundary.

Foote and Yoder's [Big Ball of Mud](https://www.laputan.org/pub/foote/mud.pdf)
describes how expedient changes accumulate into systems with weak boundaries.
Use this as a reason to contain and improve the affected area incrementally,
not to impose a new architecture across the application.

## No "and" in method names

A method name with "and" in it almost always names two responsibilities glued together. The single-responsibility principle is easy to apply at the method level — split it.

Incorrect:

```php
$service->validateAndSaveUser($payload);
```

Correct:

```php
$service->validate($payload);
$service->save($payload);
```

If the two operations are genuinely a single atomic concept ("register" being both "create user" and "send welcome email"), name the concept, not the conjunction: `$service->register($payload)`.

## Names should be contextual

A method's name should make sense in the context of the class it lives on. Once you know you are calling a method on a `Person`, repeating `Person` in the method name is noise.

Incorrect:

```php
$person->getPerson();
$user->isUserActive();
$order->cancelOrder();
```

Correct:

```php
$person->get();
$user->isActive();
$order->cancel();
```

The class name is already on the left-hand side at the call site; the method should add new information, not echo what's already there.

## Default to `private`

Visibility is part of the public API of a class. `public` means "callers everywhere may depend on this"; `protected` means "subclasses may depend on this"; `private` means "only this class depends on this". Start at `private`. Widen only when there is a concrete need.

Incorrect:

```php
class OrderService
{
    public function calculateTotal(Order $order): int { /* ... */ }
    public function applyDiscount(Order $order): int { /* ... */ }
}
```

Correct:

```php
class OrderService
{
    public function totalFor(Order $order): int { /* ... */ }

    private function calculateTotal(Order $order): int { /* ... */ }
    private function applyDiscount(Order $order): int { /* ... */ }
}
```

The narrower the public surface, the easier the class is to refactor, test, and reason about. See [Make everything private in your PHP classes](https://www.exakat.io/make-everything-private-php-classes/).

A static analyser like [`tomasvotruba/unused-public`](https://github.com/TomasVotruba/unused-public) can find `public` methods that nothing outside the class actually calls — a useful tool when adopting this practice in an existing codebase. See `phpstan.neon.dist` in this package for an opt-in hint.

## Thin `handle()` methods

`handle()` on a job, listener or console command is a dispatch point, not a place for business logic. Treat it like a controller action: pull in dependencies, delegate, return.

Incorrect:

```php
class SendInvoice implements ShouldQueue
{
    public function handle(): void
    {
        $invoice = Invoice::find($this->invoiceId);
        $pdf = PDF::loadView('invoices.pdf', ['invoice' => $invoice]);
        $path = storage_path("invoices/{$invoice->id}.pdf");
        $pdf->save($path);

        Mail::to($invoice->customer)
            ->send(new InvoiceMail($invoice, $path));

        $invoice->update(['sent_at' => now()]);
    }
}
```

Correct:

```php
class SendInvoice implements ShouldQueue
{
    public function handle(InvoiceMailer $mailer): void
    {
        $mailer->send(Invoice::findOrFail($this->invoiceId));
    }
}
```

The mailer class owns the logic, can be unit-tested without queueing, and can be reused from a controller or another job.

## No logic in routes

Route files declare the shape of the URL space. Keep them declarative — a path, an HTTP verb, and a controller method. Closures that contain real logic (database calls, conditionals, mutations) make routes harder to test, harder to cache, and tend to grow.

Incorrect:

```php
Route::get('/orders/{id}', function (int $id) {
    $order = Order::with('items')->find($id);

    if ($order === null) {
        abort(404);
    }

    return view('orders.show', ['order' => $order]);
});
```

Correct:

```php
Route::get('/orders/{order}', [OrderController::class, 'show']);
```

`route:cache` only works when all route definitions are serialisable, which excludes closures with bound variables. Controllers also pick up explicit route-model binding, form requests, middleware, and policies for free.

## Named queues

The default queue collects every kind of work — fast and slow, retryable and one-shot, customer-facing and internal. As soon as one job type backs up, every other job sitting behind it in the default queue is delayed too. Name your queues by purpose so they can be scaled, throttled and prioritised independently.

Incorrect:

```php
SendInvoice::dispatch($invoice);
```

Correct:

```php
SendInvoice::dispatch($invoice)->onQueue('emails');
ProcessImport::dispatch($file)->onQueue('imports-slow');
```

```bash
php artisan queue:work --queue=emails
php artisan queue:work --queue=imports-slow
```

The names should describe the *kind of work*, not the *kind of class* — `emails`, `webhooks`, `reports`, `imports-slow` are good; `jobs`, `mailables`, `default` are not.

## Composes with Boost

- [`architecture.md`](https://github.com/laravel/boost/blob/main/.ai/laravel/skill/laravel-best-practices/rules/architecture.md) — folder structure, namespacing, where a class lives.
- [`controllers.md`](https://github.com/laravel/boost/blob/main/.ai/laravel/skill/laravel-best-practices/rules/controllers.md) — thin-controller doctrine; the "no logic in routes" subsection above is the same rule applied one layer earlier.
- [`jobs.md`](https://github.com/laravel/boost/blob/main/.ai/laravel/skill/laravel-best-practices/rules/jobs.md) and [`queues.md`](https://github.com/laravel/boost/blob/main/.ai/laravel/skill/laravel-best-practices/rules/queues.md) — Boost owns "what a job looks like" and how to dispatch; the named-queues subsection above adds the operational dimension.
