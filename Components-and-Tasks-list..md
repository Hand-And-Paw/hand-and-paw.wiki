# Must Have
## Project Tasks

**build an API** <br>
**fetch API component**<br>

## Shared components

**Navbar component**
```js``` </br>
filename: Navbar.js </br>
component name: Navbar </br>
className="main-navbar"</br>
! logged out/ logged in version

**Navbar component**
```css```

**navbar handler**
```js```</br>
___

**Footer menu component**
```js``` </br>
filename: Footer.js </br>
component name: Footer</br>
className="footer"</br>

**Footer menu component**
```css```</br>

**footer menu handler**
```js```</br>

___

**modal component**
```js```
filename: Modal.js</br>
component name: Modal</br>
className="modal"</br>

! has div "modal-content" - that's where form goes

**modal component**
```css```</br>
___
**button component**
```js```
filename: Button.js </br>
component name: Button </br>
className="btn" </br>

**go to find animal page handler**
```js```
opens animal search page
___
**article component**
```js```</br>
filename: Article.js</br>
component name: Article</br>
className="article"</br>
creates: \<article> with  \<h1>, \<p>

**article component**
```css```

**success notification component**
```js```<br>
filename: SuccessNotification.js</br>
component name: SuccessNotification</br>
className="success-notification"</br>
! disappears in 1-2 seconds
! innerText changes depending on context

**success notification component**
```css```

___


## About Adoption page
**story card component**
```js```</br>
filename: StoryCard.js</br>
component name: StoryCard</br>

className="story-card"</br>

**more stories handler**
```js```
opens page with happy stories

**FAQ component**
```js```</br>
filename: FaqList.js</br>
component name: FaqList</br>

className="FaqList"</br>

**FAQ component**
```css```

**FAQ handler**
```js```
on click toggle answer to the question, moves down other questions;
___
___

## Find Shelter page

**remove filters handler**
```js```</br>
filename: RemoveFiltersHandler.js</br>
component name: RemoveFiltersHandler </br>
___

**search shelters menu component**
```js```</br>
filename: ShelterSearchMenu.js</br>
component name: ShelterSearchMenu</br>

className="shelter-search-menu"</br>

 fields:
 shelters- field to type
 location - dropdown menu
 pets - dropdown menu
___

**sort shelters handler**
```js```</br>

by default:
sorts shelters in alphabetical order
set animals to "all animals"

**shelters search result component**
```js```</br>
filename: ShelterSearchResults.js</br>
component name: ShelterSearchResults</br>

className="shelter-search-results"</br>

grabs array of sorted values,
renders names of shelters as links with icon indicating that you leave website</br>
render location as Province + City</br>

___
___

## Find Animal page

**fetch API component**
```js```</br>
filename: FetchApi.js</br>
component name: FetchApi</br>

**animal search menu component**
```js```
filename: AnimalSearchMenu.js</br>
component name: AnimalSearchMenu</br>

className="animal-search-menu"</br>
by default: all,
check mark by default: both</br>

**sort animals search results handler**
```js```</br>

by default: newest to oldest
calls 'pet card' for each item
___
!!!**to google how is it done**
maybe [pagination js](https://pagination.js.org/)
>**animals search result component**
```js```</br>
filename: AnimalSearchResult.js</br>
component name: AnimalSearchResult</br>

className="animal-search-result"</br>

>renders 20 'pet cards' per page
creates pages navigation on the bottom??
____

**animal card component**
```js```</br>
filename: AnimalCard.js</br>
component name: AnimalCard</br>

className="animal-card"</br>


**animal card component**
```css```</br>
!changes cursor to pointer when hover over card<br>
all card is clickable - leads to pet page

___

**add to favorites component**
```js```</br>
filename: AddToFavorites.js</br>
component name: AddToFavorites</br>

className="add-to-favorites"</br>
heart
toggles favorite: true/false

**add to favorites components**
```css```</br>
!hover effect
maybe: transparent - inactive, solid - active

 **add to favorites handler**
 ```css```
___
  **show more handler**
 ```js```</br>
 on click opens 'animal page'
___

## Animal profile page

**back to search results component**
 ```html```, ```css```</br>
filename: BackToSearchResults.js</br>
component name: BackToSearchResults</br>

className="navigation"</br>

 paragraph
 left arrow back to pet search results
___

**animal photos component**
 ```js```</br>
filename: AnimalPhotos.js</br>
component name: AnimalPhotos</br>

className="animal-photos"</br>

 !shows big picture and gallery

**animal info component**
```js```</br>
filename: AnimalInfo.js</br>
component name: AnimalInfo</br>

className="animal-info"</br>

**get in touch handler**
```js```
</br>
filename: ContactShelter.js</br>
component name: ContactShelter</br>
!calls modal with contact shelter form

**send message handler**
```js```</br>
filename: SendMessage.js</br>
component name: SendMessage</br>
sends message using ??????

___

## Add Animal page

**add animal menu component**
```js```</br>
filename: AddAnimalMenu.js</br>
component name: AddAnimalMenu</br>

className= "add-animal-menu"

**add animal menu component**
```css```

**add animal photo component**
```js```</br>
filename: AddAnimalPhoto.js</br>
component name: AddAnimalPhoto</br>
className= "add-animal-photo"

**add animal photo component**
```css```

**add animal photo handler**
```js```</br>
filename: AddAnimalPhotoHandler.js</br>
component name: AddAnimalPhotoHandler</br>


**choose animal avatar handler**
```js```</br>
filename: ChooseAnimalAvatar.js</br>
component name: ChooseAnimalAvatar</br>

**register animal handler**
___

## User Account page

**user account menu component**
```js```
**user account menu component**
```css```
**user account menu handler**
```js```

## User Favorites page

## User Added Animals page

## User Edit Profile page

> # Happy stories page
___
___

## Footer

**contact us form component**
```js```<br>
filename: ContactUsForm.js</br>
component name: ContactUsForm</br>

## Other
**contact us form component**
form to contact us 
**contact us handler**
send email to contact.handandpaw@gmail.com

___
___

# Should Have
## Find Shelter Page
**open add shelter form handler**
```js```

calls modal with add shelter form

**shelter form component**</br>
```js```
filename: AddShelterForm.js</br>
component name: AddShelterForm </br>

className="add-shelter-form" </br>

**add shelter handler**
```js```
pushes data into shelter DB,
closes modal,
calls success notification

___

# Might Have

