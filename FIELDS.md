# Output fields of the Turo Vehicle Listings Scraper

Generated from the dataset schema of the Actor. `a.b` is a nested field, `a[].b` is a field of every element in a list. Long examples are shortened.
Fields marked **personal** can identify a person, so they have no example here. Leave them out of your export if you don't need them.

| Field | Type | Description | Example |
|---|---|---|---|
| `id` | integer | Vehicle ID | **personal** |
| `url` | string | Vehicle URL | **personal** |
| `hostId` | integer | Host ID | **personal** |
| `avgDailyPrice` | object | Average Daily Price |  |
| `avgDailyPrice.amount` | number | Amount | `36.48` |
| `avgDailyPrice.currency` | string | Currency | `USD` |
| `dailyPrice` | object | Daily Price |  |
| `dailyPrice.amount` | number | Amount | `63.37` |
| `dailyPrice.currency` | string | Currency | `USD` |
| `dailyPriceBeforeDiscount` | object | Daily Price Before Discount |  |
| `dailyPriceBeforeDiscount.amount` | number | Amount | `65.5` |
| `dailyPriceBeforeDiscount.currency` | string | Currency | `USD` |
| `totalTripPrice` | object | Total Trip Price |  |
| `totalTripPrice.amount` | number | Amount | `190.09` |
| `totalTripPrice.currency` | string | Currency | `USD` |
| `totalTripPriceBeforeDiscount` | object | Total Trip Price Before Discount |  |
| `totalTripPriceBeforeDiscount.amount` | number | Amount | `196.49` |
| `totalTripPriceBeforeDiscount.currency` | string | Currency | `USD` |
| `discounts` | array | Discounts |  |
| `discounts[].type` | string | Type | `THREE_DAY_DISCOUNT` |
| `discounts[].title` | string | Title | `3+ day discount` |
| `discounts[].amount` | number | Amount | `-6.4` |
| `discounts[].currency` | string | Currency | `USD` |
| `availability` | object | Availability |  |
| `availability.start` | string | Start |  |
| `availability.end` | string | End |  |
| `completedTrips` | integer | Completed Trips | `25` |
| `imageUrl` | string | Image | **personal** |
| `numberOfSeats` | integer | Seats | `5` |
| `largeLuggageCapacity` | integer | Large Luggage Capacity | `2` |
| `tags` | array | Tag |  |
| `tags[].type` | string | Type | `UNLIMITED_MILEAGE` |
| `tags[].label` | string | Label | `Unlimited miles` |
| `badges` | array | Badge |  |
| `badges[].type` | string | Type | `GREAT_DEAL` |
| `badges[].label` | string | Label | `Great deal` |
| `isAllStarHost` | boolean | All-Star Host | `true` |
| `isFavoritedBySearcher` | boolean | Favorited by Searcher | `false` |
| `isNewListing` | boolean | New Listing | `false` |
| `location` | object | Location |  |
| `location.city` | string | City | `Los Angeles` |
| `location.country` | string | Country | `US` |
| `location.homeLocation` | object | Home Location | **personal** |
| `location.homeLocation.lat` | number | Latitude | **personal** |
| `location.homeLocation.lng` | number | Longitude | **personal** |
| `location.isDelivery` | boolean | Is Delivery | `false` |
| `location.locationId` | integer | Location ID | **personal** |
| `location.state` | string | State | `CA` |
| `location.reservationDeliveryType` | string | Reservation Delivery Type | `HOME` |
| `location.distance` | object | Distance |  |
| `location.distance.value` | number | Value | **personal** |
| `location.distance.unit` | string | Unit | `MILES` |
| `make` | string | Make | `Chevrolet` |
| `model` | string | Model | `Trax` |
| `rating` | number | Rating | `4.9583` |
| `seoCategory` | string | SEO Category | `SUV` |
| `type` | string | Type | `SUV` |
| `year` | integer | Year | `2025` |
| `details` | object | Data of the vehicle page; empty when includeDetails is off or the page could not be loaded |  |
| `details.name` | string | Listing name | **personal** |
| `details.trim` | string | Trim | `ACTIV` |
| `details.color` | string | Color | `BLACK` |
| `details.transmission` | string | Transmission | `Automatic` |
| `details.numberOfDoors` | integer | Number of doors | `4` |
| `details.fuelType` | string | Fuel type | `GASOLINE` |
| `details.fuelGrade` | string | Fuel grade | `REGULAR` |
| `details.fuelEconomy` | object | Fuel economy |  |
| `details.fuelEconomy.city` | number | City | `28` |
| `details.fuelEconomy.highway` | number | Highway | `32` |
| `details.fuelEconomy.average` | number | Average | `30` |
| `details.fuelEconomy.unit` | string | MILES_PER_GALLON or LITERS_PER_100_KILOMETERS | `MILES_PER_GALLON` |
| `details.batteryRange` | object | Battery range of electric vehicles |  |
| `details.batteryRange.value` | number | Value | `272` |
| `details.batteryRange.unit` | string | Unit | `MILES` |
| `details.vehicleClass` | string | STANDARD, DELUXE or SUPER_DELUXE | `STANDARD` |
| `details.registrationState` | string | State where the vehicle is registered | `CA` |
| `details.listedAt` | string | When the listing was created | `2025-10-31 02:46:56+00:00` |
| `details.address` | string | Approximate address with postal code | **personal** |
| `details.timeZone` | string | Time zone | `America/Los_Angeles` |
| `details.minimumAgeToRent` | integer | Minimum driver age, if the vehicle has its own | `21` |
| `details.bookingRequirements` | array | Extra requirements, e.g. a deposit |  |
| `details.bookingRequirements[].title` | string | Title | `25+ only` |
| `details.bookingRequirements[].text` | string | Text | **personal** |
| `details.insuranceProvider` | string | Insurance provider | `Travelers` |
| `details.includedDistance` | object | Distance included in the price by trip length |  |
| `details.includedDistance.daily` | object | Daily |  |
| `details.includedDistance.daily.value` | number | Value | `200` |
| `details.includedDistance.daily.unit` | string | Unit | `MILES` |
| `details.includedDistance.daily.unlimited` | boolean | Unlimited | `false` |
| `details.includedDistance.weekly` | object | Weekly |  |
| `details.includedDistance.weekly.value` | number | Value | `1050` |
| `details.includedDistance.weekly.unit` | string | Unit | `MILES` |
| `details.includedDistance.weekly.unlimited` | boolean | Unlimited | `false` |
| `details.includedDistance.monthly` | object | Monthly |  |
| `details.includedDistance.monthly.value` | number | Value | `3300` |
| `details.includedDistance.monthly.unit` | string | Unit | `MILES` |
| `details.includedDistance.monthly.unlimited` | boolean | Unlimited | `false` |
| `details.includedDistance.excessFee` | object | Fee per mile or kilometer above the limit |  |
| `details.includedDistance.excessFee.amount` | number | Amount | `0.2` |
| `details.includedDistance.excessFee.currency` | string | Currency | `USD` |
| `details.weeklyDiscountPercentage` | number | Discount for trips of a week or longer | `10` |
| `details.monthlyDiscountPercentage` | number | Discount for trips of a month or longer | `28` |
| `details.ratingCount` | integer | Rating count | `22` |
| `details.ratingBreakdown` | object | Average rating by category |  |
| `details.ratingBreakdown.cleanliness` | number | Cleanliness | `4.9` |
| `details.ratingBreakdown.maintenance` | number | Maintenance | `5` |
| `details.ratingBreakdown.communication` | number | Communication | `5` |
| `details.ratingBreakdown.convenience` | number | Convenience | `5` |
| `details.reviewCount` | integer | Review count | `24` |
| `details.favoriteCount` | integer | Number of guests who saved the vehicle | `136` |
| `details.features` | array | Main features |  |
| `details.features[].type` | string | Type | `AUX_INPUT` |
| `details.features[].label` | string | Label | `AUX input` |
| `details.extras` | array | Optional add-ons with prices |  |
| `details.extras[].type` | string | Type | `PREPAID_EV_RECHARGE` |
| `details.extras[].label` | string | Label | `Prepaid EV recharge` |
| `details.extras[].category` | string | Category | `CONVENIENCE` |
| `details.extras[].description` | string | Description | **personal** |
| `details.extras[].price` | object | Price |  |
| `details.extras[].price.amount` | number | Amount | `40` |
| `details.extras[].price.currency` | string | Currency | `USD` |
| `details.extras[].pricingType` | string | PER_TRIP or PER_DAY | `PER_TRIP` |
| `details.extras[].quantity` | integer | Available quantity | `1` |
| `details.deliveryLocations` | array | Airports and stations the host delivers to |  |
| `details.deliveryLocations[].name` | string | Name | `Los Angeles International Airport` |
| `details.deliveryLocations[].type` | string | AIRPORT or TRAIN_STATION | `AIRPORT` |
| `details.deliveryLocations[].airportCode` | string | IATA airport code | `LAX` |
| `details.deliveryLocations[].address` | string | Address | **personal** |
| `details.deliveryLocations[].lat` | number | Lat | **personal** |
| `details.deliveryLocations[].lng` | number | Lng | **personal** |
| `details.deliveryLocations[].fee` | object | Delivery fee after promotions |  |
| `details.deliveryLocations[].fee.amount` | number | Amount | `45` |
| `details.deliveryLocations[].fee.currency` | string | Currency | `USD` |
| `details.deliveryLocations[].feeBeforeDiscount` | object | Fee before discount |  |
| `details.deliveryLocations[].feeBeforeDiscount.amount` | number | Amount | `45` |
| `details.deliveryLocations[].feeBeforeDiscount.currency` | string | Currency | `USD` |
| `details.deliveryLocations[].checkInMethod` | string | Check in method | `LOCKBOX` |
| `details.deliveryLocations[].instructions` | string | Instructions | **personal** |
| `details.customDelivery` | object | Delivery to an address the guest picks |  |
| `details.customDelivery.maxDistance` | object | Max distance |  |
| `details.customDelivery.maxDistance.value` | number | Value | `2` |
| `details.customDelivery.maxDistance.unit` | string | Unit | `MILES` |
| `details.customDelivery.fee` | object | Fee |  |
| `details.customDelivery.fee.amount` | number | Amount | `20` |
| `details.customDelivery.fee.currency` | string | Currency | `USD` |
| `details.customDelivery.feeBeforeDiscount` | object | Fee before discount |  |
| `details.customDelivery.feeBeforeDiscount.amount` | number | Amount | `20` |
| `details.customDelivery.feeBeforeDiscount.currency` | string | Currency | `USD` |
| `details.imageUrls` | array | All vehicle photos | **personal** |
| `details.host` | object | Host of the vehicle | **personal** |
| `details.host.id` | integer | Id | **personal** |
| `details.host.name` | string | Name | **personal** |
| `details.host.url` | string | URL | **personal** |
| `details.host.imageUrl` | string | Image URL | **personal** |
| `details.host.rating` | number | Overall rating of the host | **personal** |
| `details.host.isAllStarHost` | boolean | Is all star host | **personal** |
| `details.host.isProHost` | boolean | Is pro host | **personal** |
