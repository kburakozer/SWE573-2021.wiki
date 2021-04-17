Description

This project will be about querying medical literature via a free search engine named “Pubmed”. Users can search documents by using keywords and retrieve abstracts and references on the topics of medical science. The aim of the project is to implement an application via which users can make queries on “Pubmed” about topics on medical science.

Requirements 

    1. User shall create account using a valid e-mail address and password.
        1.1 The system shall create new account only if the e-mail address has not been used already. (non-functional)
        1.2 The system shall compare the password provided by the user with the minimum requirements for the password.
        1.3 The system shall alert the user when the password entered by the user does not comply with the password requirements.
        1.4 The system shall create the account for the user.
    2. The user shall login the system by using her/his account name and the password.
        2.1 The user shall change the password via profile page.
        2.2 The user shall request password change if s/he forgets the password.
    3. The system shall offer premium account apart from basic account.
    4. The system shall allow admins to evaluate the premium account request of new users.
        4.1 The system shall finalize sign up process after the admin approves the request.
    5. Premium users shall use tagging feature of the system.
    6. User shall create semantic tags on the document if s/he is signed in.
        6.1 The system shall ask the user if s/he wants to tag the document.
        6.2 The system shall allow only the authorized users to tag documents. (non-functional)
        6.3 The user shall associate semantic tags with URL from wikidata.
        6.4 User shall create a tag without associating it with wikidata.
        6.5 The system shall allow users to tag a document with more than one label.
        6.6 The user shall delete the tag.
        6.7 The user shall change the URL associated with the tag.
    7. User shall make queries by using keywords.
        7.1 The system shall search the keyword as a whole without separating the words and searching each word separately. (e.g “left amygdala”). 
        7.2 User shall make advanced search by using title, abstract, authors or tags.
        7.3 User shall filter the results according to publication year.
    8. The system shall show the results to the user.
        8.1 Each result shall include the authors and publication year.
        8.2 Each result shall show the abstract.
        8.3 The abstract shown in the search page shall be limited to 150 characters. (Non-functional)
        8.4 The system shall show the total number of the results associated with the search.
    9. User shall save the search results if s/he is signed in.
        9.1 The user shall access to the previous search results that s/he saved.
    10. The user shall click the search results.
        10.1 Document page shall display the author and publication year.
        10.2 The document page shall display the abstract of the document.
        10.3 The user shall save the document so that s/he can access to the same document later.
    11. Signed-in users shall follow other signed-in users.
        11.1 The system shall notify the user that the user s/he followed tagged a document.
Interest areas
Following







