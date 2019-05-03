Implementacja AAA oraz Office 365 w oparciu o lokalną infrastrukturę Active Directory.

1. Wstęp

Projekt implementacji AAA (Authorization, Authentication and Accounting) na urządzeniach Cisco wraz z wdrożeniem produktu Office 365 w oparciu o lokalną infrastrukturę Active Directory pozwala przede wszystkim na używanie jednego konta dostępnego w środowisku lokalnym, dzięki któremu możemy się logować do wielu miejsc jednym loginem oraz hasłem. 
W oparciu o ten projekt jednym identyfikatorem będzie możliwe logowanie do kilku zwirtualizowanych w sieci lokalnej urządzeń firmy Cisco oraz do wielu aplikacji pakietu Office 365 w wersji Deweloperskiej. Aplikacje firmy Microsoft są umieszczone w chmurze Microsoft Azure, co zapewnia ich wysoką dostępność niezależnie od miejsca w którym się znajdujemy. 

Podstawowym celem tego projektu jest uzyskanie jednego konta do logowania w wielu usługach. W jednej bazie jaką jest Active Directory będą przechowywane konta użytkowników do logowania się na urządzeniach, zaś cała baza lokalna będzie synchronizowana do tej w Azure AD. Pozwoli to na logowanie się do tych usług poprzez to samo konto co do urządzeń Cisco. 