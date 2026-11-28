# JSON-LD Schema Reference for FX Detailing

This document provides reusable JSON-LD schema templates for consistency across the site.

## Base Organization Schema

Used on all pages - defines the business entity.

```json
{
  "@type": "AutoRepair",
  "@id": "https://www.fxdetailing.co.uk/#organization",
  "name": "FX Detailing",
  "legalName": "FX Detailing LTD",
  "url": "https://www.fxdetailing.co.uk/",
  "telephone": "+447548703902",
  "email": "enquiries@fxdetailing.co.uk",
  "logo": "https://www.fxdetailing.co.uk/images/logo.png",
  "image": "https://www.fxdetailing.co.uk/images/hero.jpg",
  "priceRange": "££-£££",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "The Barn, Westcoats Farm, Stan Hill",
    "addressLocality": "Charlwood",
    "addressRegion": "Surrey",
    "postalCode": "RH6 0ES",
    "addressCountry": "GB"
  },
  "geo": {
    "@type": "GeoCoordinates",
    "latitude": 51.173278248394105,
    "longitude": -0.2479991030269702
  },
  "openingHoursSpecification": [
    {
      "@type": "OpeningHoursSpecification",
      "dayOfWeek": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday"],
      "opens": "09:00",
      "closes": "17:00"
    }
  ],
  "areaServed": [
    { "@type": "AdministrativeArea", "name": "Surrey" },
    { "@type": "AdministrativeArea", "name": "West Sussex" },
    { "@type": "AdministrativeArea", "name": "London" },
    { "@type": "AdministrativeArea", "name": "Kent" },
    { "@type": "AdministrativeArea", "name": "Essex" },
    { "@type": "AdministrativeArea", "name": "East Sussex" },
    { "@type": "Country", "name": "United Kingdom" }
  ],
  "sameAs": [
    "https://www.facebook.com/profile.php?id=61576231057715",
    "https://www.instagram.com/fx_detailing__"
  ]
}
```

## LocalBusiness Schema (for location pages)

```json
{
  "@context": "https://schema.org",
  "@type": "LocalBusiness",
  "name": "FX Detailing - [LOCATION]",
  "image": "https://www.fxdetailing.co.uk/images/hero.jpg",
  "url": "https://www.fxdetailing.co.uk/locations/[slug]/",
  "telephone": "+447548703902",
  "email": "enquiries@fxdetailing.co.uk",
  "priceRange": "££-£££",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "The Barn, Westcoats Farm, Stan Hill",
    "addressLocality": "Charlwood",
    "addressRegion": "Surrey",
    "postalCode": "RH6 0ES",
    "addressCountry": "GB"
  },
  "geo": {
    "@type": "GeoCoordinates",
    "latitude": 51.173278248394105,
    "longitude": -0.2479991030269702
  },
  "openingHoursSpecification": [
    {
      "@type": "OpeningHoursSpecification",
      "dayOfWeek": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday"],
      "opens": "09:00",
      "closes": "17:00"
    }
  ],
  "areaServed": {
    "@type": "AdministrativeArea",
    "name": "[LOCATION NAME]"
  }
}
```

## Service Schema Template

```json
{
  "@type": "Service",
  "@id": "https://www.fxdetailing.co.uk/[service]/#service",
  "url": "https://www.fxdetailing.co.uk/[service]/",
  "name": "[Service Name]",
  "serviceType": "[Service Type]",
  "provider": { "@id": "https://www.fxdetailing.co.uk/#organization" },
  "description": "[Service description]",
  "areaServed": [
    { "@type": "AdministrativeArea", "name": "Surrey" },
    { "@type": "AdministrativeArea", "name": "London" }
  ],
  "hasOfferCatalog": {
    "@type": "OfferCatalog",
    "name": "[Service] Packages",
    "itemListElement": [
      {
        "@type": "Offer",
        "itemOffered": { "@type": "Service", "name": "[Package name]" },
        "priceSpecification": { 
          "@type": "PriceSpecification", 
          "price": "XXX.00", 
          "priceCurrency": "GBP" 
        }
      }
    ]
  }
}
```

## Implementation Notes

1. **Consistency**: Use the exact same Organization @id across all pages
2. **Pricing**: Pull from `/site/data/pricing.json` for all schema prices
3. **Locations**: Pull NAP data from `/site/data/locations.json`
4. **Service Pages**: Include both Organization and Service in @graph
5. **Location Pages**: Use LocalBusiness schema with location-specific areaServed

## Social Media Links

- Facebook: https://www.facebook.com/profile.php?id=61576231057715
- Instagram: https://www.instagram.com/fx_detailing__
