

##### Quelle est la différence entre First() et FirstOrDefault() ?
First lève une exception si la collection est vide, FirstOrDefault() retourne la valeur par défaut ou null pour les types reference.

##### Comment fait-on un ForEach() sur un IEnumerable ?

##### Quelle est la différence entre IEnumerable et IQueryable ?

##### Connaissez-vous la fonction Aggregate de LINQ ? Pourriez-vous me montrer comment elle fonctionne ("juste la lambda expression") ?

#####Comment fait-on un left outer join en LINQ ?
```c#
    Person magnus = new Person { FirstName = "Magnus", LastName = "Hedlund" };
    Person terry = new Person { FirstName = "Terry", LastName = "Adams" };
    Person charlotte = new Person { FirstName = "Charlotte", LastName = "Weiss" };
    Person arlene = new Person { FirstName = "Arlene", LastName = "Huff" };
    
    Pet barley = new Pet { Name = "Barley", Owner = terry };
    Pet boots = new Pet { Name = "Boots", Owner = terry };
    Pet whiskers = new Pet { Name = "Whiskers", Owner = charlotte };
    Pet bluemoon = new Pet { Name = "Blue Moon", Owner = terry };
    Pet daisy = new Pet { Name = "Daisy", Owner = magnus };
    
    // Create two lists.
    List<Person> people = new List<Person> { magnus, terry, charlotte, arlene };
    List<Pet> pets = new List<Pet> { barley, boots, whiskers, bluemoon, daisy };
    
    var query = from person in people
		join pet in pets on person equals pet.Owner into gj
		from subpet in gj.DefaultIfEmpty()
		select new { 
			person.FirstName, 
			PetName = (subpet == null ? String.Empty : subpet.Name) 
		};
```