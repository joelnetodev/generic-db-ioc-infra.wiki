##  Welcome to the generic-db-ioc-infra wiki!

CustomInfra.Simple it's a Simple IoC and DataBase framework that requires [SimpleInjector 4.0.6](https://www.nuget.org/packages/SimpleInjector/4.0.6) and [Entityframwork 6.0](https://www.nuget.org/packages/EntityFramework/6.0.0) to work!

It was designed for **DDD** pattern, that make usage of Services and Repository **Interfaces** and also works with **Code First** Database, that requires Entities and Tables Mapping.

Take a look on the solution example on google drive: [CustomInfraTutorialSource](https://drive.google.com/open?id=0ByGaSJ0W1rlgSTc2dlpDTTFuc1E)

**Using the container**

To register another implementation in code, juste use the container register. And to use the service instance, just get an instance on the container.

<configSections>

    IoCInfra.Container.Register<IinterfaceTeste, ClassTeste>();

    var serviceTestInstance = IoCInfra.Container.GetInstance<IServiceTest>();

</configSections>

**Previous Configuration to Work**

To use the automatic Dependency Injection or/and automatic DbContext configuration, in main application make sure the config file has the following lines:

<configSections>

    <section name="CustomInfra.Injector.Simple" type="System.Configuration.NameValueSectionHandler" />
    <section name="CustomInfra.DataBase.Simple" type="System.Configuration.NameValueSectionHandler" />

</configSections>

To filter the dlls on base directory that starts with given name for automatic registration of interfaces:

<configSections>

    <CustomInfra.Injector.Simple>
        <add key="StartNameAssemblies" value="CustomInfraTutorial." />
        or
        <add key="StartNameAssemblies" value="CustomInfraTutorial.Repo,OtherDll.Service" />
    </CustomInfra.Injector.Simple>

</configSections>

To filter the dlls on base directory that starts with given name for automatic table mapping on DbContext:

<configSections>

    <CustomInfra.DataBase.Simple>
        <add key="StartNameAssemblies" value="CustomInfraTutorial.Repo" />
        or
        <add key="StartNameAssemblies" value="CustomInfraTutorial.Repo,OtherDll.Map" />
    </CustomInfra.DataBase.Simple>

</configSections>

You can put as many assemblies as you want, as long as you use ',' to separete them.

For versions under 6.0 the key name is 'StartNameAssembly', separeted by ';'.

**Application Start**

Still in the main project, on start class (like 'program.cs' for console and form and 'global.ascx' for web) call 'StartDbContextConfiguration' method to register the IDbContextInfra with Scoped LifeCycle and initiate by reflection the mapped CodeFirst classes with the 'DbInfraMap' attribute.

Still on start class, call 'StartAttributeRegistration' method to initiate by reflection the registration for interfaces that contains 'IoCInfraRegister' attribute.

<configSections>

    DbInfra.StartDbContextConfiguration("ConnectionStringName");
    IoCInfra.StartAttributeRegistration();

</configSections>

For version 7.0, there is an overload of 'StartDbContextConfiguration' method to every DbContext be created with a transaction with a setted Isolation Level. If 'SaveChanges' was called with parameter 'true', then the transaction will be commited. If was not, the transaction will be rollback by the Dispose of the DbContext. Take a look at **Working with the repositories on Services** and **DbContext Lifecycle** for more information.

**Automatic interface registration for dependency injection**

The interface 'IServiceTest' must have the 'IoCInfraRegister' attribute notation. As the example below:

<configSections>

    [IoCInfraRegister]
    public interface IServiceTest
    {   ...   }

</configSections>
 
That way, the 'StartAttributeRegistration' method will work when its been called and will register on the containter all the interfaces that contains 'IoCInfraRegister' attribute and its implementation classes. As long as the assemblies, in the base directory, have the initial name setted on **Previous Configuration to Work**.

**Mapping**

To automatic mapping configuration on DbContext, make sure that the MapClass has the 'DbInfraMap' notation.
<configSections>

    [DbInfraMap]
    public class EntityMap : EntityTypeConfiguration<EntityObj>
    {   ...   }

</configSections>

When DbContext its been called for a repository class, it will seek the repository assemblies, in the base directory, that have the initial name setted on **Previous Configuration to Work**.

**Repository Interfaces**

To use the inversion of control in repositories, make sure that the interfaces will inherit from 'IDbInfraRepository<>'.
Don't forget the 'IoCInfraRegister' notation.
<configSections>

    [IoCInfraRegister]
    public interface IEntityRepository : IDbInfraRepository<EntityObj>
    {   ...   }

</configSections>

**Repository Classes**

To Repository classes works, make sure that it will inherit from 'DbInfraRepository<>'.

That way, the whole package of methods, dbEntities and context will be enabled to usage.

<configSections>

    public class EntityRepository : DbInfraRepository<EntityObj>, IEntityRepository
    {
        public List<EntityObj> Select(string nome)
        {
            return (from p in DbEntity
                    join o in SetDbEntity<OtherMappedEntity>() on o.Id equals p.OtherId
                    where p.Nome.Contains(nome)
                    select p).ToList();
        }

        public List<CustomEntityObj> SelectCustomEntity()
        {
            return ExecuteSqlQuery<CustomEntityObj>("Select T.Id Id, T.Descricao Descricao from Tabela_Teste T").ToList();
        }
 
        public void DeleteCustom()
        {
            ExecuteSqlCommand("Delete from Tabela_Teste");
        }
    }

</configSections>

For versions under 6.0 there is no SetDbEntity<>() for join statement.

You can also use a non-generic repository 'DbInfraRepository'. As you don't have a entity POCO typed, you are just allowed to use 'ExecuteSqlQuery' and 'ExecuteSqlCommand' from Repository inheritance.

For versions under 6.5 the methods names are 'SqlQuery' and 'SqlCommand' :

**Working with the repositories on Services**

To work with repository in service implementations, make sure that the whole set of repository usages are inside the scope in 'IoCInfra.BeginScope()' usings (because DbContext has been registered for ScopedLifeCycle, to dispose the object when it ends and memory usage issues).

The repository infra provides Add, Update, Delete, SaveChanges methods and the interface-created methods signatures as well.

<configSections>

    public class ServiceTest : IServiceTest
    {
        readonly IEntityRepository entityRepo;
        public ServiceTest(IEntityRepository entityRepo)
        {
            this.entityRepo = entityRepo;
        }

        public void TestMethod()
        {
            var entitiesObjs = entityRepo.ConsultarPorNome("José");
                
            var otherEntitiesInside = pessoas.SelectMany(x => x.Telefones).ToList();

            otherEntitiesInside[0].Numero = "55555555555";
            otherEntitiesInside[1].Numero = "22222222222";

            entityRepo.SaveChanges();

            entityRepo.Add(new EntityObj {Nome = "Joel"});
            entityRepo.DeleteById(1);

            entityRepo.SaveChanges();
        }
    }

</configSections>

**DbContext Lifecycle**

For version 7.0, the DbContext lifecyle is **PerWebRequest**, witch means that every request it's a new dbcontext that is disposed by the end of the request. **No need to use inside some scope or previous configuration**.

For version 6.5, the DbContext lifecyle is **Scoped**, which means that must be created a scope to work inside of it.
Is also possible to begin a scope with transaction to commit or rollback a series of changes.

The example bellow shows how to call a method from a service that uses respository to perform some action in database.

<configSections>

    public class ServiceController : Controller
    {
        public void PerformSomeAction()
        {
            var servInstance= IoCInfra.Container.GetInstance<IServiceTest>();

            using (DbInfra.BeginDbContextScope())
            {
                servInstance.TestMethod();
            }

            or

            using (var dbScope = DbInfra.BeginDbContextScopeWithTransaction(IsolationLevel.ReadUncommitted))
            {
                servInstance.TestMethod();

                dbScope.Commit();
            }
        }
    }

</configSections>

For versions under 6.5 there are no transactions support implemented and the scope is created by the IoCInfra as: 'using (IoCInfra.BeginScope())'.

To use transaction with the previous versions, the example bellow can be followed: 

<configSections>

    var servInstance= IoCInfra.Container.GetInstance<IServiceTest>();

    using (IoCInfra.BeginScope())
    {
        using (TransactionScope tran = new TransactionScope())
        {
            servInstance.TestMethod();
            tran.Complete();
        }
    }

</configSections>

**Thanks for reading**