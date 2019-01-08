In order to exemplify what JollazApiQueries can do, you'll see a class named Person being cited along this wiki. This is the properties it has:

    `
    public enum Gender
    {
        Male,
        Female
    }

    public class ContactInfo
    {
        public string Telephone { get; set; }

        public string Email { get; set; }
    }

    public class PersonAdress
    {
        public string AddressLine1 { get; set; }
        
        public string AddressLine2 { get; set; }
    }

    public class Person
    {
        public string Name { get; set; }

        public int Age { get; set; }

        public Gender Gender { get; set; }

        public bool IsChild => this.Age < 18;

        public ContactInfo ContactInfo { get; set; }

        public ICollection<PersonAdress> Addresses { get; set; }

        public Person()
        {
            this.Addresses = new List<PersonAdress>();
        }

    }
    `