# yfusion
--
    import "github.com/iCurlmyster/yfusion"


## Usage

#### type BusinessMigratedError

```go
type BusinessMigratedError struct {
	Code          string
	Description   string
	NewBusinessID string `json:"new_business_id"`
}
```

BusinessMigratedError - Represents the error returned from an HTTP 301 response
on certain requests

#### type BusinessSearchData

```go
type BusinessSearchData struct {
	Total      int
	Businesses []GeneralBusinessInfo
	Region     map[string]interface{}
}
```

BusinessSearchData - The data returned from the Business Search route

#### type BusinessSearchParams

```go
type BusinessSearchParams struct {
	Term       *string
	Location   *string
	Latitude   *float64
	Longitude  *float64
	Radius     *int
	Categories *string
	Locale     *string
	Limit      *int
	Offset     *int
	SortBy     *string
	Price      *string
	OpenNow    *bool
	OpenAt     *int
	Attributes *string
}
```

BusinessSearchParams - Options to use when sending a request to the Business
Search route. Location is Mandatory if Latitude and Longitude are not specified.
Latitude and Longitude are required if Location is not specified. All other
fields are optional.

#### func (*BusinessSearchParams) Params

```go
func (bs *BusinessSearchParams) Params() (string, error)
```
Params - Return the set BusinessSearchParams fields in a query param string

#### func (*BusinessSearchParams) SetAttributes

```go
func (bs *BusinessSearchParams) SetAttributes(s string)
```
SetAttributes - Set additional attributes to filter on.

options: 
- hot_and_new (popular businesses that recently joined yelp) 
- request_a_quote (businesses that actively reply to request a quote inquries) 
- reservation (businesses with yelp reservations)
- waitlist_reservation (businesses with yelp waitlist bookings)
- cashback (businesses that offer yelp cash back)
- deals (businesses offering yelp deals)
- gender_neutral_restrooms (businesses with gender netural restrooms)
- open_to_all (businesses which are open to all)

#### func (*BusinessSearchParams) SetCategories

```go
func (bs *BusinessSearchParams) SetCategories(s string)
```
SetCategories - Set the categories to filter on

Get full list of categories here:
https://www.yelp.com/developers/documentation/v3/all_category_list

#### func (*BusinessSearchParams) SetLatitude

```go
func (bs *BusinessSearchParams) SetLatitude(i float64)
```
SetLatitude - Set the latitude to query for

#### func (*BusinessSearchParams) SetLimit

```go
func (bs *BusinessSearchParams) SetLimit(i int)
```
SetLimit - Set the limit of returned businesses

#### func (*BusinessSearchParams) SetLocale

```go
func (bs *BusinessSearchParams) SetLocale(s string)
```
SetLocale - Set the locale.

#### func (*BusinessSearchParams) SetLocation

```go
func (bs *BusinessSearchParams) SetLocation(s string)
```
SetLocation - Set the location to focus on

#### func (*BusinessSearchParams) SetLongitude

```go
func (bs *BusinessSearchParams) SetLongitude(i float64)
```
SetLongitude - Set the longitude to query for

#### func (*BusinessSearchParams) SetOffset

```go
func (bs *BusinessSearchParams) SetOffset(i int)
```
SetOffset - Set the offset starting point in the list of businesses

#### func (*BusinessSearchParams) SetOpenAt

```go
func (bs *BusinessSearchParams) SetOpenAt(i int)
```
SetOpenAt - Set the filter to show business that open at a certain time

#### func (*BusinessSearchParams) SetOpenNow

```go
func (bs *BusinessSearchParams) SetOpenNow(b bool)
```
SetOpenNow - Set the flag to only show if businesses are open now. True means to
only show businesses that are open currently False means to show all businesses

#### func (*BusinessSearchParams) SetPrice

```go
func (bs *BusinessSearchParams) SetPrice(s string)
```
SetPrice - Set the price to filter on

options:
- 1 = $
- 2 = $$
- 3 = $$$
- 4 = $$$$

You can also combine like so: "1, 2, 3" which filters results for "$, $$, $$$"

#### func (*BusinessSearchParams) SetRadius

```go
func (bs *BusinessSearchParams) SetRadius(i int)
```
SetRadius - Set how wide the search radius should be.

The max is 40000 meters or about 25 miles.

#### func (*BusinessSearchParams) SetSortBy

```go
func (bs *BusinessSearchParams) SetSortBy(s string)
```
SetSortBy - Set how the return values should be sorted

options:
- best_match
- rating
- review_count
- distance

#### func (*BusinessSearchParams) SetTerm

```go
func (bs *BusinessSearchParams) SetTerm(s string)
```
SetTerm - Set the terms to query for

#### type CategoriesInfo

```go
type CategoriesInfo struct {
	Alias string
	Title string
}
```

CategoriesInfo - Category data returned on Business data

#### type Coords

```go
type Coords struct {
	Latitude  float64
	Longitude float64
}
```

Coords - Latitude and Longitude data

#### type DetailedBusinessInfo

```go
type DetailedBusinessInfo struct {
	GeneralBusinessInfo
	Phone        string
	Photos       []string
	Hours        []HoursInfo
	Transactions []string
	IsClaimed    bool `json:"is_claimed"`
	// Attributes is only visible for Yelp Fusion VIP clients
	Attributes map[string]interface{}
	Error      *BusinessMigratedError
}
```

DetailedBusinessInfo - Data returned from a Business Details request

#### type GeneralBusinessInfo

```go
type GeneralBusinessInfo struct {
	Categories  []CategoriesInfo
	Coordinates *Coords
	// DisplayPhone is a user friendly version of the phone number to display
	DisplayPhone string `json:"display_phone"`
	Distance     float64
	ID           string
	Alias        string
	ImageURL     string `json:"image_url"`
	// IsClosed - Whether a business has been permanently closed
	IsClosed bool `json:"is_closed"`
	Location *Loc
	Name     string
	// Price - value is either $, $$, $$$, or $$$$
	Price        string
	Rating       float64
	ReviewCount  int `json:"review_count"`
	URL          string
	Transactions []string
}
```

GeneralBusinessInfo - Data about a Business

#### type HoursInfo

```go
type HoursInfo struct {
	HoursType string `json:"hours_type"`
	Open      []OpenInfo
	IsOpenNow bool `json:"is_open_now"`
}
```

HoursInfo - Data about hours for the business

#### type Loc

```go
type Loc struct {
	Address1       string
	Address2       string
	Address3       string
	City           string
	Country        string
	DisplayAddress []string `json:"display_address"`
	State          string
	ZipCode        string `json:"zip_code"`
	CrossStreets   string `json:"cross_streets"`
}
```

Loc - Location information including Address, City, Country, DisplayAddresses,
State, and ZipCode

#### type OpenInfo

```go
type OpenInfo struct {
	IsOvernight bool `json:"is_overnight"`
	// End and Start are 24 hour clocks
	End   string
	Day   int
	Start string
}
```

OpenInfo - Data about when the business is open

#### type ReviewInfo

```go
type ReviewInfo struct {
	ID          string
	Rating      int
	User        UserInfo
	Text        string
	TimeCreated *time.Time `json:"time_created"`
	URL         string
}
```

ReviewInfo - Represents review info data inside of the return data from review
request

#### type ReviewsData

```go
type ReviewsData struct {
	Total             int
	PossibleLanguages []string `json:"possible_languages"`
	Reviews           []*ReviewInfo
	Error             *BusinessMigratedError
}
```

ReviewsData - Represents the return data from a business review request

#### type UserInfo

```go
type UserInfo struct {
	ID         string
	ProfileURL string `json:"profile_url"`
	ImageURL   string `json:"image_url"`
	Name       string
}
```

UserInfo - Represents user info data inside of a review

#### type YelpFusion

```go
type YelpFusion struct {
}
```

YelpFusion - Object to interact with Yelp's Fusion v3 API

#### func  NewYelpFusion

```go
func NewYelpFusion(key string) *YelpFusion
```
NewYelpFusion - Generate a new YelpFusion object with a given API key

#### func  NewYelpFusionWithClient

```go
func NewYelpFusionWithClient(key string, client *http.Client) *YelpFusion
```
NewYelpFusionWithClient - Generate a new YelpFusion object with a given API key
and http client object

#### func (*YelpFusion) SearchBusiness

```go
func (yf *YelpFusion) SearchBusiness(bus *BusinessSearchParams) (*BusinessSearchData, error)
```
SearchBusiness - Use the Business Search route with the given
BussinesSearchParams options returns the parsed BusinessSearchData object

#### func (*YelpFusion) SearchBusinessDetails

```go
func (yf *YelpFusion) SearchBusinessDetails(busID string) (*DetailedBusinessInfo, error)
```
SearchBusinessDetails - Query details about a business, given its ID The error
field on the DetailedBusinessInfo object will only be populated if an HTTP 301
status code is returned In which case you can resend the request with the
NewBusinessID from the error field on the DetailedBusinessInfo object. Otherwise
error should be nil.

returns the parsed DetailedBusinessInfo object

#### func (*YelpFusion) SearchBusinessDetailsWithLocale

```go
func (yf *YelpFusion) SearchBusinessDetailsWithLocale(ctx context.Context, busID, locale string) (*DetailedBusinessInfo, error)
```
SearchBusinessDetailsWithLocale - Query details about a business, given its ID
with context. The error field on the DetailedBusinessInfo object will only be
populated if an HTTP 301 status code is returned In which case you can resend
the request with the NewBusinessID from the error field on the
DetailedBusinessInfo object. Otherwise error should be nil.

With the option of specifing a locale. (An empty string for locale will leave
the parameter off) returns the parsed DetailedBusinessInfo object

#### func (*YelpFusion) SearchBusinessDetailsWithLocaleResponse

```go
func (yf *YelpFusion) SearchBusinessDetailsWithLocaleResponse(ctx context.Context, busID, locale string) (*http.Response, error)
```
SearchBusinessDetailsWithLocaleResponse - Query details about a business, given
its ID.

With the option of specifing a locale. (An empty string for locale will leave
the parameter off) returns the Response from the request

#### func (*YelpFusion) SearchBusinessResponse

```go
func (yf *YelpFusion) SearchBusinessResponse(ctx context.Context, bus *BusinessSearchParams) (*http.Response, error)
```
SearchBusinessResponse - Use the Business Search route with the given
BusinessSearchParams options returns the Response from the request

#### func (*YelpFusion) SearchBusinessReviews

```go
func (yf *YelpFusion) SearchBusinessReviews(busID string) (*ReviewsData, error)
```
SearchBusinessReviews - Query for reviews for a particular business The error
field on the ReviewsData object will only be populated if an HTTP 301 status
code is returned In which case you can resend the request with the NewBusinessID
from the error field on the ReviewsData object. Otherwise error should be nil.

#### func (*YelpFusion) SearchBusinessReviewsWithLocale

```go
func (yf *YelpFusion) SearchBusinessReviewsWithLocale(ctx context.Context, busID, locale string) (*ReviewsData, error)
```
SearchBusinessReviewsWithLocale - Query for reviews for a particular business
The error field on the ReviewsData object will only be populated if an HTTP 301
status code is returned In which case you can resend the request with the
NewBusinessID from the error field on the ReviewsData object. Otherwise error
should be nil.

The locale defaults to en_US if left blank.

#### func (*YelpFusion) SearchBusinessReviewsWithLocaleResponse

```go
func (yf *YelpFusion) SearchBusinessReviewsWithLocaleResponse(ctx context.Context, busID, locale string) (*http.Response, error)
```
SearchBusinessReviewsWithLocaleResponse - Query for reviews for a particular
business

The locale defaults to en_US if left blank. Returns the response from the
request

#### func (*YelpFusion) SearchBusinessWithContext

```go
func (yf *YelpFusion) SearchBusinessWithContext(ctx context.Context, bus *BusinessSearchParams) (*BusinessSearchData, error)
```
SearchBusinessWithContext - Use the Business Search route with the given
BussinesSearchParams options and context returns the parsed BusinessSearchData
object

#### func (*YelpFusion) SearchBusinessesByPhone

```go
func (yf *YelpFusion) SearchBusinessesByPhone(phoneNumber string) (*BusinessSearchData, error)
```
SearchBusinessesByPhone - Query Businesses by a phone number.

The phone number must start with a "+" and the country code.

#### func (*YelpFusion) SearchBusinessesByPhoneResponse

```go
func (yf *YelpFusion) SearchBusinessesByPhoneResponse(ctx context.Context, phoneNumber string) (*http.Response, error)
```
SearchBusinessesByPhoneResponse - Query Businesses by a phone number.

The phone number must start with a "+" and the country code. Returns the
response from the request

#### func (*YelpFusion) SearchBusinessesByPhoneWithContext

```go
func (yf *YelpFusion) SearchBusinessesByPhoneWithContext(ctx context.Context, phoneNumber string) (*BusinessSearchData, error)
```
SearchBusinessesByPhoneWithContext - Query Businesses by a phone number.

The phone number must start with a "+" and the country code.
