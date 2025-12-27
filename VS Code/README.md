# Supabase Edge Functions for Mailchimp and Power Apps Integration

This project sets up Supabase edge functions to integrate Mailchimp with Microsoft Power Apps.

## Setup

1. Install Supabase CLI: `brew install supabase`
2. Initialize the project: `supabase init`
3. Start local development: `supabase start` (requires Docker)

## Environment Variables

Set the following secrets in your Supabase project:

- `MAILCHIMP_API_KEY`: Your Mailchimp API key
- `MAILCHIMP_LIST_ID`: The ID of the Mailchimp audience list

## Edge Functions

### mailchimp-subscribe

Subscribes an email to a Mailchimp list.

**Endpoint:** `POST /functions/v1/mailchimp-subscribe`

**Request Body:**
```json
{
  "email": "user@example.com",
  "firstName": "John",
  "lastName": "Doe"
}
```

**Response:**
```json
{
  "success": true,
  "data": { ... }
}
```

## Usage with Power Apps

In Power Apps, use the HTTP action to call the edge function endpoint with the appropriate headers and body.

## Deployment

Deploy functions: `supabase functions deploy mailchimp-subscribe`