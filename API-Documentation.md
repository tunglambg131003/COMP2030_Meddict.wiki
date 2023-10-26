# public API 

## `/search`: **Search possible words from a pattern.** 
### Explanation
Return possible words that contains the `cribs`. Possible words are word that **includes** the `cribs`. The cribs is case-insensitive, which means the user can search each of these variants: `sCience`, `Science`, `SCIENCE`, etc. The returned words will include both words that start, end and contains the `cribs`. Also, the language of the `cribs` will also be passed in order to speed up the query. 

For example, for query `science`: 
+ `science`
+ `pseudoscience`
+ `sciences`
### Call
```
GET /search/{cribs}?lang={language}
``` 
### Input parameters & Output
#### Input parameters

| input    | type   | value     | explanation                                             |
| -------- | ------ | --------- | ------------------------------------------------------- |
| `cribs`  | string | string    | A string that clients want to receive the search result |
| language | string | `en`/`vn` | Language to perform the query                                                        |
#### Output 
The return values will be a JSON array. Each of the element has this form:

| key                 | type   | explanation                            |
| ------------------- | ------ | -------------------------------------- |
| `id`                | int    | index for the word                     |
| `en`                | string | English version                        |
| `vn`                | string | Vietnamese version                     |
| `word_type`         | string | English word types (see more below)    |
| `word_type_vn`      | string | Vietnamese word types (see more below) | 
| `en_sound_location` | string | URL to the English sound               |
| `vn_sound_location` | string | URL to the Vietnamese sound            |
| `illustration_link` | string | URL to the illustration string         |

For example, for the query of `cây` in `vn`:
```javascript
[
...
{
	en: "asafetida",
	en_sound_location: "./data/sounds/en/49.mp3",
	vn: "a ngùy (cây)",
	vn_sound_location: "./data/sounds/vn/49.mp3",
	word_type: "n",
	word_type_vn: "danh từ"
},
...
]
```
From these information, the client can request to the location of sounds & illustration to show. 