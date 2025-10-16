# Babel Core Module - Architecture Overview

**Author:** Mack Palomäki with AI assistance  
**Version:** 1.0.0  
**Date:** 2025-10-15  
**License:** MIT  

---

**Module:** `babel.core`  
**Purpose:** Core locale representation and locale data access for the Babel internationalization library  
**Version Context:** This analysis is based on Babel 2.x codebase (2013-2024)

---

## Table of Contents

1. [Module Overview](#module-overview)
2. [Core Components](#core-components)
3. [Data Flow](#data-flow)
4. [Key Algorithms](#key-algorithms)
5. [Public API](#public-api)
6. [Data Sources](#data-sources)
7. [Design Patterns](#design-patterns)
8. [Integration Points](#integration-points)

---

## Module Overview

### Purpose
The `babel.core` module provides the fundamental abstraction for working with locale identifiers and locale-specific data. It serves as the foundation for all locale-aware operations in Babel, including number formatting, date/time formatting, and message translation.

### Key Responsibilities
- Parse and validate locale identifiers (e.g., 'en_US', 'zh_Hans_CN')
- Provide access to CLDR (Common Locale Data Repository) data
- Resolve locale aliases and likely subtags
- Negotiate best-match locales between user preferences and available options
- Expose locale-specific formatting patterns and display names

### Module Exports
```python
__all__ = [
    'UnknownLocaleError',  # Exception for invalid locales
    'Locale',              # Main locale representation class
    'default_locale',      # System locale detection
    'negotiate_locale',    # Locale matching algorithm
    'parse_locale'         # Locale identifier parser
]
```

---

## Core Components

### 1. The `Locale` Class

The `Locale` class is the primary interface for accessing locale-specific data. It encapsulates:

**Core Attributes:**
- `language`: ISO 639 language code (e.g., 'en', 'zh')
- `territory`: ISO 3166 country/region code (e.g., 'US', 'CN')
- `script`: ISO 15924 script code (e.g., 'Hans', 'Latn')
- `variant`: Language variant (e.g., 'POSIX', '1901')
- `modifier`: Additional modifier after '@' symbol (e.g., 'euro')

**Design:** Lazy-loading pattern for locale data
- Data is loaded from pickled `.dat` files only when accessed
- Reduces memory footprint for applications using multiple locales
- Internal `__data` and `__data_identifier` manage loading state

**Data Categories Exposed:**
The Locale class provides ~40 properties organized into logical groups:

1. **Display Names**: languages, territories, scripts, variants
2. **Number Formatting**: decimal_formats, currency_formats, percent_formats, number_symbols
3. **Date/Time**: date_formats, time_formats, datetime_formats, months, days, eras
4. **List Formatting**: list_patterns
5. **Measurement**: measurement_systems, character_order
6. **Pluralization**: plural_form, ordinal_form

### 2. Global Data Access

**Function:** `get_global(key: _GLOBAL_KEY) -> Mapping[str, Any]`

Provides access to locale-independent data stored in `babel/global.dat`:

- `zone_aliases`: Timezone alias mappings
- `territory_currencies`: Currency usage by territory
- `likely_subtags`: Locale expansion rules (e.g., 'en' → 'en_Latn_US')
- `language_aliases`, `territory_aliases`, `script_aliases`, `variant_aliases`
- Plus 10 other global data categories

**Implementation Detail:**
- Uses module-level `_global_data` singleton
- Lazy loads on first access
- Raises informative error if data files missing (common in source checkouts)

### 3. Locale Identifier Parsing

**Functions:**
- `parse_locale(identifier, sep='_')` - Breaks locale string into components
- `get_locale_identifier(tup, sep='_')` - Rebuilds locale string from components

**Supported Formats:**
```
language                          # 'en'
language_TERRITORY                # 'en_US'
language_Script_TERRITORY         # 'zh_Hans_CN'
language_TERRITORY_VARIANT        # 'en_US_POSIX'
language_TERRITORY@modifier       # 'de_DE@euro'
```

**Parsing Rules:**
1. Extracts modifier (after '@') first
2. Strips encoding (e.g., '.UTF-8') if present
3. Validates component formats:
   - Language: 2-3 lowercase letters
   - Script: 4 letters, title case
   - Territory: 2 uppercase letters OR 3 digits (UN M.49 code)
   - Variant: Specific format requirements (4+ chars)
4. Raises `ValueError` for malformed identifiers

### 4. Locale Negotiation

**Function:** `negotiate_locale(preferred, available, sep='_', aliases=LOCALE_ALIASES)`

Implements content negotiation algorithm (similar to HTTP Accept-Language):

**Algorithm:**
1. Normalize all identifiers to lowercase for comparison
2. Try exact matches first
3. Apply alias mapping (e.g., 'no' → 'nb_NO')
4. Fall back to language-only match (e.g., 'de_DE' matches 'de')
5. Return first match in preference order, or None

**Use Case:** Web applications matching browser locale preferences to available translations

### 5. System Locale Detection

**Function:** `default_locale(category=None, aliases=LOCALE_ALIASES)`

Reads system environment variables to determine default locale:

**Variable Priority:**
1. `category` (e.g., 'LC_MESSAGES')
2. `LANGUAGE` (can be colon-separated list)
3. `LC_ALL`
4. `LC_CTYPE`
5. `LANG`

**Special Handling:**
- 'C' and 'POSIX' pseudo-locales → 'en_US_POSIX'
- Applies LOCALE_ALIASES mapping
- Returns None if no valid locale found

---

## Data Flow

### Locale Instantiation Flow

```
User Code
    ↓
Locale.__init__('en', 'US')
    ↓
Constructs identifier: "en_US"
    ↓
Checks: localedata.exists("en_US")?
    ↓ YES
Stores __data_identifier = "en_US"
    ↓
Returns Locale instance (data not loaded yet)
    ↓
User accesses: locale.currencies
    ↓
Triggers _data property
    ↓
localedata.load("en_US") reads en_US.dat
    ↓
Wraps in LocaleDataDict
    ↓
Returns requested data
```

### Locale.parse() with Likely Subtag Resolution

```
Locale.parse('zh_TW')
    ↓
parse_locale('zh_TW') → ('zh', 'TW', None, None)
    ↓
Try: Locale('zh', 'TW', None, None)
    ↓ FAILS (zh_TW.dat doesn't exist)
    ↓
resolve_likely_subtags == True?
    ↓ YES
Apply language_aliases
Apply territory_aliases  
Apply script_aliases
    ↓
Lookup: get_global('likely_subtags')['zh_TW']
    ↓ Returns 'zh_Hant_TW'
    ↓
parse_locale('zh_Hant_TW') → ('zh', 'TW', 'Hant', None)
    ↓
Try: Locale('zh', 'TW', 'Hant', None)
    ↓ SUCCESS (zh_Hant_TW.dat exists)
    ↓
Returns Locale instance
```

**Note:** The likely subtag resolution in the code includes fallback logic that attempts multiple combinations. This is explicitly documented as "not entirely correct but good enough (tm)" - a pragmatic solution for backward compatibility.

---

## Key Algorithms

### 1. Likely Subtag Resolution (Lines ~330-395)

**Purpose:** Expand incomplete locale identifiers to their most likely full form

**Problem:** User specifies 'zh_TW' but locale data exists as 'zh_Hant_TW' (Traditional Chinese script)

**Solution Strategy:**
1. Try loading the locale as-is
2. If fails and resolve_likely_subtags=True:
   - Normalize components using alias mappings
   - Look up full identifier in likely_subtags table
   - Try loading expanded form
   - Fall back to language-only lookup
   - Try various component combinations

**Edge Cases Handled:**
- 'ZZ' territory code (unknown) → None
- 'Zzzz' script code (unknown) → None
- Modifier preservation through expansion process

**Code Quality Note:** The implementation includes comments acknowledging it's not a complete ICU-compliant solution, but provides "good enough" functionality for common cases. This is honest technical debt documentation.

### 2. Locale Comparison (Lines ~397-411)

**Equality Test:** Component-wise comparison of all five attributes

**Hash Implementation:** Tuple hash of all components for use in sets/dicts

**Design Note:** Uses `getattr()` with `hasattr()` check rather than `isinstance()` check. This allows duck-typing - any object with the right attributes can compare equal to a Locale.

---

## Public API

### Instantiation Methods

```python
# Direct instantiation
locale = Locale('en', territory='US')

# Parse from string
locale = Locale.parse('en-US', sep='-')
locale = Locale.parse('de_DE@euro')  # with modifier

# System default
locale = Locale.default(category='LC_MESSAGES')

# Content negotiation
locale = Locale.negotiate(
    preferred=['de_DE', 'en_US'],
    available=['de_AT', 'en_GB', 'fr_FR']
)
```

### Data Access Patterns

All locale data is accessed via properties (lazy-loaded):

```python
# Display names
locale.display_name          # "English (United States)"
locale.languages['de']       # "German"
locale.territories['FR']     # "France"

# Number formatting
locale.number_symbols['latn']['decimal']  # "."
locale.currencies['EUR']     # "Euro"
locale.decimal_formats[None] # NumberPattern

# Date/Time formatting  
locale.months['format']['wide'][1]  # "January"
locale.date_formats['short']        # DateTimePattern
locale.time_zones['America/New_York']['long']['daylight']

# Other
locale.plural_form(5)        # 'other'
locale.text_direction        # 'ltr' or 'rtl'
```

### Utility Functions

```python
# Parse locale string
lang, territory, script, variant = parse_locale('en_US')
lang, territory, script, variant, modifier = parse_locale('de@euro')

# Build locale string
identifier = get_locale_identifier(('de', 'DE', None, '1999'))
# → 'de_DE_1999'

# System locale
locale_str = default_locale('LC_MESSAGES')

# Negotiate best match
best = negotiate_locale(
    preferred=['fr_FR', 'en_US'],
    available=['fr_CA', 'en_GB']
)
# → 'fr_CA' (matches language)
```

---

## Data Sources

### Locale Data Files (.dat)

**Location:** `babel/locale-data/*.dat` (not shown in this module)

**Format:** Python pickle files containing `LocaleDataDict` structures

**Content:** CLDR data compiled from Unicode's Common Locale Data Repository

**Loading:** Lazy-loaded via `localedata.load()` function (external module)

### Global Data File

**Location:** `babel/global.dat`

**Loading:** Module-level singleton, loaded once on first `get_global()` call

**Size:** Contains 15 different mapping categories used across all locales

### LOCALE_ALIASES Dictionary

**Purpose:** Hard-coded mapping of simple language codes to full locale identifiers

**Example:**
```python
'de' → 'de_DE'    # German defaults to Germany
'en' → 'en_US'    # English defaults to United States  
'no' → 'nb_NO'    # Norwegian defaults to Bokmål variant
```

**Rationale:** Web browsers often send language-only codes, but applications need full locale identifiers for proper formatting

---

## Design Patterns

### 1. Lazy Loading Pattern

**Implementation:**
```python
@property
def _data(self) -> localedata.LocaleDataDict:
    if self.__data is None:
        self.__data = localedata.LocaleDataDict(
            localedata.load(self.__data_identifier)
        )
    return self.__data
```

**Benefits:**
- Memory efficiency: data loaded only when needed
- Startup performance: defer expensive I/O
- Allows creating many Locale instances cheaply

**Trade-off:** First property access incurs I/O cost

### 2. Proxy Properties Pattern

All 40+ data properties follow the same pattern:
```python
@property
def currencies(self) -> localedata.LocaleDataDict:
    return self._data['currency_names']
```

**Benefits:**
- Consistent interface
- Type hints at property level
- Lazy loading delegated to `_data`
- Easy to document

### 3. Factory Methods Pattern

Three class methods provide alternative construction:
- `Locale.default()` - from system environment
- `Locale.parse()` - from string identifier
- `Locale.negotiate()` - from preference lists

**Design:** Separates concerns - `__init__` is low-level, class methods are high-level

### 4. Singleton Pattern (Module-Level)

```python
_global_data = None  # Module-level singleton

def get_global(key):
    global _global_data
    if _global_data is None:
        _global_data = pickle.load(...)
    return _global_data.get(key, {})
```

**Rationale:** Global data is read-only and shared across all locales

---

## Integration Points

### Internal Dependencies

1. **babel.localedata** - Provides `LocaleDataDict` wrapper and data loading
2. **babel.plural** - Provides `PluralRule` class for pluralization logic

### External Dependencies

1. **Python standard library:**
   - `os` - Environment variable access for system locale
   - `pickle` - Deserialization of .dat files
   - `collections.abc` - Type hints for Iterable/Mapping

### Downstream Consumers (Implied)

Based on the data exposed, this module serves:
- `babel.numbers` - Number/currency formatting (uses number_symbols, decimal_formats, etc.)
- `babel.dates` - Date/time formatting (uses date_formats, time_zones, etc.)
- `babel.messages` - Message translation (uses plural_form)
- `babel.units` - Unit formatting (uses unit_display_names)

### Data Format Dependency

**Critical:** This module depends on the structure of CLDR data compiled into .dat files. Changes to CLDR import process or Unicode CLDR updates may require code changes.

**Versioning Note:** Docstrings include warnings that internal data structures "may change between versions"

---

## Error Handling

### Exception Hierarchy

```python
UnknownLocaleError(Exception)
    ↑
    Raised when locale data doesn't exist
```

**Usage:**
```python
try:
    locale = Locale.parse('xyz_ABC')
except UnknownLocaleError as e:
    print(e.identifier)  # 'xyz_ABC'
```

### Error Conditions

1. **Missing Data Files**
   - Trigger: `babel/global.dat` not found
   - Error: `RuntimeError` with build instructions
   - Context: Common in source checkouts before running CLDR import

2. **Invalid Locale Identifier**
   - Trigger: Malformed string passed to `parse_locale()`
   - Error: `ValueError` with details
   - Examples: Non-alphabetic language code, extra components

3. **Unknown Locale**
   - Trigger: Valid identifier but no corresponding .dat file
   - Error: `UnknownLocaleError`
   - Note: Can be suppressed with `resolve_likely_subtags=False`

4. **Type Errors**
   - Trigger: Passing non-string to `Locale.parse()`
   - Error: `TypeError`

---

## Performance Considerations

### Memory Usage

**Per-Locale Overhead:**
- Locale instance: ~200 bytes (5 string attributes + object overhead)
- Locale data: ~50-500KB per locale (loaded lazily)

**Optimization:** Use locale identifiers (strings) for storage; parse to Locale objects only when needed

### I/O Characteristics

**Cold Start:**
- First `get_global()` call: ~1-5ms to load global.dat
- First property access per Locale: ~5-50ms to load locale .dat file

**Warm:**
- Subsequent access: Dictionary lookup only (~microseconds)

**Recommendation:** For high-performance applications, pre-load commonly used locales during initialization

### Algorithmic Complexity

**Locale.parse() with likely_subtags:**
- Best case: O(1) - direct match
- Worst case: O(k) where k = number of fallback attempts (~3-5 typically)
- Involves multiple dictionary lookups in global data

**negotiate_locale():**
- O(n × m) where n = len(preferred), m = len(available)
- Includes string operations (lower(), split(), replace())

---

## Testing Considerations

### Doctest Coverage

The module includes extensive doctests in docstrings:
- 50+ inline examples demonstrating API usage
- Tests embedded in class/function documentation
- Serve dual purpose: documentation + regression testing

**To run:** `python -m doctest babel/core.py`

### Edge Cases Requiring Test Coverage

1. **Locale parsing:**
   - Three-digit territory codes (UN M.49)
   - Modifiers with special characters
   - Empty components after separator
   - Mixed separators (should fail)

2. **Likely subtag resolution:**
   - Circular references in likely_subtags table
   - Missing fallback chains
   - Script/variant preservation during expansion

3. **Environment variable handling:**
   - LANGUAGE with multiple colon-separated values
   - Mixed case in environment values
   - Charset encodings in locale strings

4. **Comparison operations:**
   - Hash collisions
   - Duck-typed objects vs Locale instances
   - None-valued components

---

## Known Limitations & Technical Debt

### Explicitly Documented in Code

1. **Line ~355-358:** "From here onwards is some very bad likely subtag resolving. This whole logic is not entirely correct but good enough (tm)"
   - Reason: Quick fix for zh_TW upgrade issue
   - Future: Should implement ICU-compliant fuzzy locale objects

2. **Line ~186:** "TODO(3.0): always return a 5-tuple"
   - Current: `parse_locale()` returns 4-tuple or 5-tuple depending on modifier presence
   - Impact: Type inconsistency, requires runtime checks
   - Breaking change required for fix

3. **Modifier handling:**
   - Modifiers are passed through verbatim in display names
   - No validation of modifier values
   - Limited documentation of valid modifiers

### Potential Issues (Not Documented)

1. **Thread safety:**
   - Module-level `_global_data` singleton has no locking
   - Risk: Race condition if multiple threads call `get_global()` simultaneously on first load
   - Mitigation: Python GIL may provide protection, but not guaranteed

2. **Cache management:**
   - No mechanism to unload locale data
   - Long-running process using many locales accumulates memory
   - No LRU eviction or manual cache control

3. **Error recovery:**
   - If .dat file is corrupted, pickle.load() will raise
   - No fallback or partial data recovery

---

## Migration & Compatibility Notes

### Version Compatibility Markers

- `@versionadded:: 0.9` - Several properties added in version 0.9
- `@versionadded:: 1.0` - `get_language_name()` method

### Data Format Stability

**Warning in docstrings:**
> "The internal structure of the data may change between versions"

**Implication:**
- Don't rely on exact dict structure in production code
- Use provided properties/methods, not direct `_data` access
- Test against each Babel version upgrade

### Breaking Changes (Potential Future)

1. `parse_locale()` return type standardization (TODO comment)
2. Likely subtag algorithm replacement
3. LocaleDataDict internal structure changes

---

## Recommendations for Users

### Best Practices

1. **Always use `Locale.parse()` instead of direct `__init__`**
   ```python
   # Good: handles likely subtags and validation
   locale = Locale.parse('zh_TW')
   
   # Risky: may fail if exact match not found
   locale = Locale('zh', 'TW')
   ```

2. **Cache Locale instances where appropriate**
   ```python
   # Avoid: re-parsing on every request
   for item in items:
       locale = Locale.parse(user_locale)
       format_number(item.price, locale=locale)
   
   # Better: parse once
   locale = Locale.parse(user_locale)
   for item in items:
       format_number(item.price, locale=locale)
   ```

3. **Use negotiate_locale() for user preference matching**
   ```python
   user_locales = request.accept_languages  # ['de-DE', 'en-US']
   available = ['de_DE', 'de_AT', 'en_GB', 'fr_FR']
   locale = Locale.negotiate(user_locales, available, sep='-')
   ```

4. **Handle UnknownLocaleError gracefully**
   ```python
   try:
       locale = Locale.parse(user_input)
   except UnknownLocaleError:
       locale = Locale.default()  # Fall back to system locale
   ```

### Anti-Patterns to Avoid

1. **Don't access `_data` directly** - use properties
2. **Don't assume all locales exist** - always handle UnknownLocaleError
3. **Don't parse the same locale repeatedly** - cache results
4. **Don't rely on internal data structure** - use API methods

---

## Summary

The `babel.core` module provides a well-designed, lazy-loading abstraction over CLDR locale data. Its key strengths are:

- **Comprehensive:** Exposes ~40 categories of locale data through clean properties
- **Flexible:** Multiple instantiation methods for different use cases
- **Efficient:** Lazy loading minimizes memory and I/O overhead
- **Pragmatic:** Includes workarounds and fallbacks for real-world scenarios

The code includes honest documentation of its limitations (likely subtag resolution) and technical debt (modifier handling, return type inconsistency), which helps maintainers plan future improvements.

**Primary Use Cases:**
1. Locale negotiation in web applications
2. Foundation for number/date/time formatting
3. Accessing localized display names
4. Pluralization rules for message catalogs

**When to Use:**
- Building internationalized applications
- Implementing locale-aware formatters
- Creating locale selection interfaces

**When to Look Elsewhere:**
- Simple string translation only → use `gettext`
- Custom locale data → build your own data layer
- Performance-critical tight loops → pre-compute formatted values

---

## Document Metadata

**Generated:** 2025-10-15  
**Source File:** `babel/core.py` (Babel 2.x series, copyright 2013-2024)  
**Analysis Method:** Static code analysis with docstring extraction  
**Limitations:** This document reflects code structure only; runtime behavior may vary with different CLDR data versions

**For Implementation Details:**
- See unit tests in `tests/test_core.py`
- See CLDR data import process in `scripts/import_cldr.py`  
- See related modules: `babel.localedata`, `babel.plural`

**For API Usage:**
- See official documentation at https://babel.pocoo.org/
- See doctests embedded in source code
- See example applications in `examples/` directory

---

## License

Copyright (c) 2025 Mack Palomäki

This documentation is licensed under the MIT License. See LICENSE.txt for full details.
