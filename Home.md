##  Welcome to the generic-db-ioc-infra wiki!

CustomInfra.Simple it's a Simple IoC and DataBase framework that requires [SimpleInjector 4.0.6](https://www.nuget.org/packages/SimpleInjector/4.0.6) and [Entityframwork 6.0](https://www.nuget.org/packages/EntityFramework/6.0.0) to work!

It was designed for **DDD** pattern, that make usage of Services and Repository **Interfaces** and also works with **Code First** Database, that requires Entities and Tables Mapping.

Take a look on the solution example on google drive: [CustomInfraTutorialSource](https://drive.google.com/open?id=0ByGaSJ0W1rlgSTc2dlpDTTFuc1E)

**Initial Configuration to Work**

In main application make sure the config file has the previous configuration:
<configSections>

    <section name="CustomInfra.Injector.Simple" type="System.Configuration.NameValueSectionHandler" />
    <section name="CustomInfra.DataBase.Simple" type="System.Configuration.NameValueSectionHandler" />

</configSections>

To filter the repository dlls on base directory that starts with given name for automatic registration of interfaces
<configSections>

    <CustomInfra.Injector.Simple>
        <add key="StartNameAssembly" value="CustomInfraTutorial." />
        or
        <add key="StartNameAssembly" value="CustomInfraTutorial.Repo,OtherDll.Service" />
    </CustomInfra.Injector.Simple>

</configSections>

To filter the repository dlls on base directory that starts with given name for automatic table mapping on DbContext
<configSections>

    <CustomInfra.DataBase.Simple>
        <add key="StartNameAssembly" value="CustomInfraTutorial.Repo" />
        or
       <add key="StartNameAssembly" value="CustomInfraTutorial.Repo,OtherDll.Map" />
    </CustomInfra.DataBase.Simple>

</configSections>

You can put as many assembly as you want, as long as you use ',' to separete them.

**Application Start and Previous Configuration**

Still in the main project, on start class ('program.cs' for console and form and 'global.ascx' for web) call 'StartDbContextConfiguration' method to register the IDbContextInfra with Scoped LifeCycle and initiate by reflection the mapped CodeFirst classes with the 'DbInfraMap' attribute.

Still on start class, call 'StartAttributeRegistration' method to start the assembly registration for interfaces that contains 'IoCInfraRegister' attribute.

<configSections>

    DbInfra.StartDbContextConfiguration("ConnectionStringName");
    IoCInfra.StartAttributeRegistration();

</configSections>

**Automatic interface registration for dependency injection**

To get the Implemetation objects you should use 'IoCInfra.Container.GetInstance' method. For example:
<configSections>

    var serviceTest = IoCInfra.Container.GetInstance<IServiceTest>();

</configSections>

The interface 'IServiceTest' must have the 'IoCInfraRegister' attribute notation. As the example below:
<configSections>

    [IoCInfraRegister]
    public interface IServiceTest
    {
    }

</configSections>
 
That way, the 'StartAttributeRegistration' method will work when its been called and will register on the containter all the interfaces that contains 'IoCInfraRegister' notation and its implementation classes. As long as the assemblies, in the base directory, have the initial name setted on **Initial Configuration to Work**.

**Repository Interfaces**

To use the inversion of control in repositories, make sure that the interfaces will inherit from 'IDbInfraRepository<>'.
Don't forget the 'IoCInfraRegister' notation.
<configSections>

    [IoCInfraRegister]
    public interface IEntityRepository : IDbInfraRepository<EntityObj>
    {
    }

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
                    where p.Nome.Contains(nome)
                    select p).ToList();
        }

        public List<CustomEntityObj> SelectCustomEntity()
        {
            return SqlQuery<CustomEntityObj>("Select T.Id Id, T.Descricao Descricao from Tabela_Teste T").ToList();
        }
 
        public void DeleteCustom()
        {
            SqlCommand("Delete from Tabela_Teste");
        }
    }

</configSections>

You can also use a non-generic repository. As you don't have a entity POCO typed, you are just allowed to use 'SqlQuery' and 'SqlCommand' from Repository inheritance:

<configSections>

    public class OtherEntityRepository : DbInfraRepository, IOtherEntityRepository
    {
        public List<CustomEntityObj> SelectCustomEntity()
        {
            return SqlQuery<CustomEntityObj>("Select T.Id Id, T.Descricao Descricao from Tabela_Teste T").ToList();
        }
 
        public void DeleteCustom()
        {
            SqlCommand("Delete from Tabela_Teste");
        }
    }

</configSections>

**Mapping**

To automatic mapping configuration on DbContext, make sure that the MapClass has the 'DbInfraMap' notation.
<configSections>

    [DbInfraMap]
    public class EntityMap : EntityTypeConfiguration<EntityObj>
    {
    }

</configSections>

When DbContext its been called for a repository class, it will seek the repository assemblies, in the base directory, that have the initial name setted on **Initial Configuration to Work**.

**Working with the repositories on Services**

To work with repository in service implementations, make sure that the wole set of repository usages are inside the scope in 'IoCInfra.BeginScope()' using.

The repository infra will provide Add, Update, Delete, SaveChanges methods and the EntityRepository methods signatures as well.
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
            using (IoCInfra.BeginScope())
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
    }

</configSections>

There is no problem if you are using two or more repositories, as long as they are inside the scope, they will share the same DbContext if the IDbContextInfra had been registered as scoped lifecycle, if it had not, it doesn't need the Scope, thus each repository will have its own DbContext, acoording to the chosen life cycle (but it will not be disposed).

**Using the container**

To register another implementation in code, juste use the container register. And to use the service instance, just get an instance on the container.

<configSections>

    IoCInfra.Container.Register<IinterfaceTeste, ClassTeste>();

    var serviceTestInstance = IoCInfra.Container.GetInstance<IServiceTest>();

</configSections>

**Thanks for reading**