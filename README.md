# Auto Tip Allegro Assistant

Internal project for assisting Auto Tip with customer communication on Allegro.

## Purpose

The assistant is intended to help process customer questions about automotive replacement parts sold by Auto Tip, including EACS products such as air-conditioning and power-steering hoses.

## Planned workflow

1. Receive or retrieve a customer question from an authorized Allegro integration.
2. Identify the product and relevant listing or catalog information.
3. Prepare a Polish response grounded in verified product data and company documentation.
4. Initially present the proposed response for human review and approval.
5. Consider automatic sending only after testing, validation, and explicit configuration.

## Integrations

- Allegro REST API: planned integration for customer messaging, subject to the applicable Allegro API permissions and OAuth configuration.
- Base.com: existing sales and listing workflow. This project should not modify or replace the current Base.com connection.
- GitHub: project documentation and version control.

## Data and security

- Do not commit access tokens, client secrets, passwords, customer personal data, or other credentials to this repository.
- Store credentials in a secure secrets manager or environment configuration.
- Request only the API permissions needed for the implemented features.
- Keep a human approval step enabled until response quality and operational behavior have been tested.
- Handle customer data only as needed to answer the relevant inquiry.

## Current status

The GitHub repository is initialized. Allegro OAuth setup, API permissions, message retrieval, response generation, and sending workflow remain to be implemented and tested.

## Owner

Auto Tip Adrian Szechnicki

## Product brand

EACS - Expert Auto Components Supplier
