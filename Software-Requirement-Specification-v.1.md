# **Description**

This project will be about querying medical literature via a free search engine named “Pubmed”. Users can search documents by using keywords and retrieve abstracts and references on the topics of medical science. The aim of the project is to implement an application via which users can make queries on “Pubmed” about topics on medical science.

# **Requirements**
## **Sign-up**
1. User shall create account using a valid e-mail address and password.  
1.1 The system shall create new account only if the e-mail address has not been used already. (non-functional)  
1.2 The system shall compare the password provided by the user with the minimum requirements for the password.  
1.3 The system shall alert the user when the password entered by the user does not comply with the password requirements.  
1.4 The password shall include at least one uppercase character. (non-functional)  
1.5 The password shall be at least 6 character long. (non-functional)  
1.6 The system shall create the account for the user.  
2. The user shall login the system by using her/his account name and the password.  
2.1 The user shall change the password via profile page.  
2.2 The user shall request password change if s/he forgets the password.  
3. The system shall offer registered account apart from basic account to be able to tag documents.  
4. The system shall allow admins to evaluate the registered account request of new users.  
4.1 The system shall finalize sign up process after the admin approves the request.  
## **Tagging**
5. Registered users shall use tagging feature of the system.  
6. User shall create semantic tags on the document if s/he is signed in.  
6.1 The system shall include a button for the user if s/he wants to tag the document.  
6.2 The system shall allow only the authorized users to tag documents. (non-functional)  
6.3 The user shall associate semantic tags with URL from wikidata.  
6.4 User shall create a tag without associating it with wikidata.  
6.5 The system shall allow users to tag a document with more than one label.  
6.6 The user shall delete the tag.  
6.7 The user shall change the URL associated with the tag.  
## **Search**
7. User shall make queries by using keywords.  
7.1 The system shall search the keyword as a whole without searching each word separately. (e.g “left amygdala”).  
7.2 User shall make advanced search by using title, abstract, authors or tags.  
7.3 User shall filter the results according to publication year.  
8. The system shall show the results to the user.  
8.1 Each result shall include the authors and publication year.  
8.2 Each result shall show the abstract of the document.  
8.3 The abstract shown in the search page shall be limited to 200 characters. (Non-functional)  
8.4 The system shall show the total number of the results associated with the search.  
9. User shall save the search results if s/he is signed in.  
9.1 The user shall access the previous search results that s/he saved.  
10. The user shall click the search results to see the document detail.  
10.1 Document page shall display the author and publication year.  
10.2 The document page shall display the abstract of the document.  
10.3 The user shall save the document so that s/he can access to the same document later. 
## **Following** 
11. The user shall access the profile page of other users.  
11.1 Signed-in users shall follow other signed-in users.  
11.2 The system shall notify the user that the user s/he followed tagged a document.  
11.3 The user shall see the tags of other people.  
11.4 The user shall see whom other user follows.  

  
  
# **SCENARIOS**

**Scenario 1**  
Tarik Arslan is a 50 years old doctor who occasionally searches for documents in medical science domain. He is married and has a kid. He currently works for a hospital. One day, he encounters a patient whose symptoms seem to be unknown by the doctor. Therefore, he wants to search for new articles on cervical disk hernia. 
1)	Tarik goes home after work and wants to research cervical disk hernia.
2)	He logs in the system and writes “cervical disk hernia” in search bar and hits the enter.
3)	The system searches for the keyword “cervical disk hernia” and brings the results.
4)	The doctor starts checking the results one by one. He wants to make sure that the system should bring results pertaining to the whole keyword, not part of it. It is important for him because each word in the keyword might relate to different type of ailment.
5)	 As he is familiar to the research on the domain conducted years ago, he wants to filter the search results by year.
6)	After filtering the results, he manages to find new research conducted in the domain. 
7)	He saves the document he finds helpful so that he can access the same document whenever he wants.


**Scenario 2**

Atakan Yilmaz is a 40 years old scientist who conduct research on various topics in medical science domain. He is working on a project where he wants to find association between death rate of covid cases and vitamin d deficiency. He wants to tag the documents with proper labels by associating them with wikidata entries.
1)	Atakan yilmaz logs in the system at the office and searches for the document he wants to analyze.
2)	After the results appears on the screen he starts reading the abstracts one by one.
3)	He finds that some of the abstracts are useful in his research; therefore he wants to tag them with proper labels so that other researchers who wants to search for documents with tags can use those tags.
4)	When he clicks the related document the system offers him the functionality to label the document. He clicks the tag button and a new box opens.
5)	He can choose tags from the list which was prepared by the system automatically by checking the most used tags. Otherwise, he can create his own tag by clicking new tag button.
6)	He clicks the new tag button and the system ask him the name of the tag.
7)	After he chooses the proper tag name he wants to associate the tag with wikidata entry. Therefore, he copies the address of the related wikidata URL adress to the box in the system.
8)	After he enters the wikidata address to the system he click the confirm button.
9)	When the process is finalizes he can see the tags he entered.


**Scenario 3**

Seda Yardimci is a medical student who studies neurology at a reputable university. She wants to follow scientists so that she can be notified about the activities of those scientists.
1)	Seda logs in the system and searches for documents by using keywords.
2)	She browse through the results and checks the tags that she thinks are relevant to the topic she wants to research.
3)	When a document is relevant to her research topic she wants to check who tagged the document.
4)	She clicks on the document and a new page opens.
5)	In the page she finds the account names who provided the tags.
6)	She clicks the account name and a profile page opens.
7)	She clicks the follow button to be notified about the activities of the account.
8)	When the account she follows tags another document or follows another account, she is notified.



# **MOCKUPS**

## Home Page
![Home](https://github.com/kburakozer/SWE573-2021/blob/main/mockup/Home.JPG)

## **Search Page**
![Search Page](https://github.com/kburakozer/SWE573-2021/blob/main/mockup/Search_Page.JPG)

## **Advanced Search**
![Advanced Search1](https://github.com/kburakozer/SWE573-2021/blob/main/mockup/Advanced%20search%201.JPG)

## **Advanced Search**
![Advanced Search 2](https://github.com/kburakozer/SWE573-2021/blob/main/mockup/Advanced%20search%202JPG.JPG)

## **Document Page**
![Document Page](https://github.com/kburakozer/SWE573-2021/blob/main/mockup/Document%20Page.JPG)

## **Tagging Page**
![Tagging](https://github.com/kburakozer/SWE573-2021/blob/main/mockup/Tagging.JPG)

## **Other Profiles**
![Other Profiles](https://github.com/kburakozer/SWE573-2021/blob/main/mockup/Other%20Profiles.JPG)

## **Profiles**
![Profile Page & Following](https://github.com/kburakozer/SWE573-2021/blob/main/mockup/Follow.JPG)