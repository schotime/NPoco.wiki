I have to classes:
public class User
    {
        public int Id { get; set; }
        public string Login { get; set; }
        public string Password { get; set; }
        public string FirstName { get; set; }
        public string LastName { get; set; }
        public DateTime CreationDate { get; set; }
        public bool IsActive { get; set; }
        public int UserRoleId { get; set; }
    }

and 
public class User
    {
        public int Id { get; set; }
        public string Login { get; set; }
        public string Password { get; set; }
        public string FirstName { get; set; }
        public string LastName { get; set; }
        public DateTime CreationDate { get; set; }
        public bool IsActive { get; set; }
        public int UserRoleId { get; set; }
    }

and snippet of code:

using (IDatabase db = new Database("CN"))
            {
                var client = db.SingleById<Client>(1);
                List<Client> clients = db.Fetch<Client>("select * from Clients c inner join users u on u.Id = c.UserId");
            }

SingleById throws exception:
An unhandled exception of type 'System.Data.SqlClient.SqlException' occurred in NPoco.dll
Additional information: Invalid column name 'User__Id'.
Invalid column name 'User__Login'.
Invalid column name 'User__Password'.
Invalid column name 'User__FirstName'.
Invalid column name 'User__LastName'.
Invalid column name 'User__CreationDate'.
Invalid column name 'User__IsActive'.
Invalid column name 'User__UserRoleId'.

and db.Fetch<Client>... get proper amount of objects and populates reference objects.

Why? What am I doing wrong?