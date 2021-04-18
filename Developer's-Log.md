# 2017 - 2019 
- Co-authored book, [Postcard Impressions of Early 20th-Century Singapore: perspectives from the Japanese community](http://ctsdh.org/tracesoftime/resources/postcard-impressions-of-early-20th-century-singapore-perspectives-from-the-japanese-community/)
- Got familiar with range of sources available for research on the pre-war Japanese community in Singapore 
- Learnt about _nengajō_ during time working in Japan (2017-2019)
# 2019 
- Started MA Program in Digital Humanities at Loyola University Chicago
- Began work on creating a digital archive for work at the Women and Leadership Archives, Loyola University Chicago 
# 2020
## Spring 2020
- Took class in Digital Humanities design; generated concept for digital project and created a technical report 
- Took class on archival practices; learnt about DCMES and good archival practices
- Learnt about ethics, copyrights, fair use in digital projects; identified applications for own project
- Began creating documentation for digital archive at the Women and Leadership Archives
## Summer 2020
- Approached repository for permissions to use postcards and advertisements
- Read sources to identify hotels and eateries to search for on repository
## Fall 2020
- Took class on WordPress development; learnt about ACF, templates; developed first working draft of the site
# 2021
## January 
- Identified preliminary batch of postcards
- Completed research on hotels and businesses identified in postcards
- Decided not to include notices of address changes, search for personnel etc. If an advertisement was posted multiple times across different newspapers, only the first instance will be included since there is otherwise little additional information that can be obtained in including 10 ads with the same words, apart from showing which newspapers the hotel advertised in (and perhaps answering some questions about perceived readership, but that’s not the point of my repository, which is to bring together resources with information on the Japanese pre-war community) 

## February 
- **Feb 4:** Moved files from local development enviroment to cPanel. 
- **Feb 5:** Uploaded all images and metadata. 
- **Feb 9:** Authored guide on "Hotels" - found text not aligning well.
- **Feb 11:** Fixed text alignment issue by using Columns block. Removed comment widget. Updated home page.
- **Feb 18:** Inspired by Newberry's Digital Collections for the Classroom. Authored guide on "Pre-war Japanese community" and revised guide on "Pre-war Japanese community"
- **Feb 19:** Adjusted size of cards and card text. Made advertisements and postcards sub-categories instead of tags. Realized cards got cut off after 10 posts. Confused as to why that was happening and as I was attempting to use Post Grid plugin to resolve the issue, I realized that it might be because I had set my blog posts to show 10 in the General Settings. Changed upper limit of posts.
- **Feb 25:** Conducted usability testing
- **Feb 26:** WP MapIt, plugin for map, works! Entered pin locations manually. Adjusted map size. 
- **Feb 27:** After usability test feedback, decided to see what postcards could be uploaded that would tell a story in and of themselves instead of being used to support a point i.e “Here’s a picture of Tanjong Katong! It was a tourist spot!” versus “Here’s a picture of a Japanese woman posing. Such posing was done by karayuki-san etc” (I am interested in the latter)
        - Postcards should feature interesting info on the back of the postcard I can read
        - Featured Japanese individuals on the front
        - Known sites with Japanese design features
## March
- **March 4, 5, 11, 12:** Select and upload new items. Contact NLB for outstanding images. 
- **March 15:** Site 90% complete, just need to add categories for pop-ups of places on map. Authored guide on karayuki-san.
- **March 16:** Used WP Extended Search plugin to include tags and ACF in search results.
- **March 23:** Created logo using Adobe Spark; chose template since colors match color scheme. Xi Min assisted in suggesting text and icon layout. Wrote out explanatory pages for About section.
- **March 30:** Entire website disappeared; only an Omeka Classic site was displayed on the front end. Fixed issue by removing old files from server folder.

## April
- **April 1:** Met with Niamh to discuss copyrights and creative commons licenses. 
- **April 6:** Final capstone class, lots of helpful feedback. Website crashed after class while I was making edits. Archive.php did not display cards correctly. Re-enqueued Bootstrap stylesheet which solved the issue.
- **April 9 - 10:** Incorporated classmates' feedback. Added reading suggestions, adjusted font size, removed confusing links between posts, removed comments.
- **April 15 - 20:** Tidy up documentation, prepare for presentation.
    - **April 18:** Finally got search results to display as cards. Created a search.php file using relevant code from index.php. Replaced the following: 
```php
if ( have_posts() ) {

		$i = 0;

		while ( have_posts() ) {
			$i++;
			if ( $i > 1 ) {
				echo '<hr class="post-separator styled-separator is-style-wide section-inner" aria-hidden="true" />';
			}
			the_post();

			get_template_part( 'template-parts/content', get_post_type() );

		}
	} elseif ( is_search() ) {
		?>
```
with the code from my archive.php file. This also made something interesting happen - commas started being ignored as characters in the search results. When I searched for "233, Bencoolen Street" previously, street addresses that didn't have that comma would not be displayed. With my adapted code, however, even street addresses without that comma are now being displayed.

- **April 21:** Capstone defense!
    
 