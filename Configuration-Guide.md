# Checkstyle configuration
Add the module StereotypeCheck as shown below to your checkstyle configuration file.

We suggest to set the severity of the check from warning to error, after the code shows no problems from this check. This helps to get fast feedback, because most build tools/IDEs break on errors by default.

The file-property references an additional configuration file containing the definitions of the stereotypes and its dependencies. In the exmaple below this file is in the same directory as the checkstyle configuration file.

    <module name="Checker">
        ...
        <module name="TreeWalker">
            ...
            <module name="StereotypeCheck">
                <property name="severity" value="error"/>
                <property name="file" value="${config_loc}/checkstyle-stereotype.xml"/>
            </module>
            ...
        </module>
        ...
    </module>
# checkstyle-stereotype.xml
The checkstyle-stereotype.xml is the central configuration file. If there are many modules that should to follow this configuration, version this file in a central repository and distribute it to the modules by your build tool.
The content of this file can be validated against an [XSD-Schema](../blob/master/stereotype.check.plugin/src/main/resources/checkstyle-stereotype.xsd).

A complete example can be found [here](../blob/master/stereotype.check.plugin.test/src/test/resources/stereotype.xml)
### applicationpackage 
    <applicationpackage name="info.novatec.architecture.check.testclasses"/>
All classes of all packages that start with one of these applicationpackage are checked. All dependencies to classes that do not start with one of this names are ignored by the check. 
E.g. A class info.novatec.architecture.check.testclasses.app1.TestPs has two imports 
* org.apache.commons.lang3.StringUtils (ignored)
* info.novatec.architecture.check.testclasses.app2.TestController (checked)

Multiple applicationpackage can be defined. There must be one applicationpackage.

### excludedclasses
    <excludedclasses regexp=".*UnitTest"/>
    <excludedclasses regexp=".*IntTest"/>
Sometimes there are classes in an applicationpackage that should not be checked. e.g. all Unit-Tests and Integration-Tests. Therefore one or more regular expression can be defined. If a class matches one of these regular expression it is excluded. The excludedclasses tag is optional.

### dependency
    <dependency from="util" to="util" />
    <dependency from="util" to="dto" />
The dependency tag is used to allow that a stereotype has a dependency (an import or a full-qualified-class-reference) to a class of another stereotype. In the example above a utility class can have a dependency to another utility class stereotype and to a data transfer object stereotype. 

All dependencies that are not configured are implicitly not allowed. By default a stereotype can not have a dependency to itself. This dependency must be specified explicitly. 

For the configuration there are no circular dependecies allowed. This is verified by the checker, when reading this file.

The values of the "from" and "to" attribute references the "id" attribute of a stereotype tag described below.

### stereotype
    <stereotype id="util">
        <postfix name="Util" condition="sufficient" />
        <package name=".*" condition="necessary" />
        <interface name="info.novatec.architecture.check.testclasses.core.fwk.common.util.Util" ondition="necessary" />
    </stereotype>

Each stereotype has an id that can be referenced by the dependency tag. A stereotype is defined by one or more of the follwing conditions
* postfix
* package
* annotation
* baseclass
* interface

#### condition attribute
Each of the above tags of a stereotype must have a condition-attribute, which can be sufficient or necessary.
* sufficient - a sufficient condition determines if a class belongs to a stereotype. e.g. if a sufficient postfix Util is defined and a class has this postfix, the class belongs to the stereotype. If a class belongs to a stereotype all other conditions must be satisfied. There must be at minimum one sufficient condition for a stereotype, and one of them must be postfix or package.
* necessary - a necessary condition does not determine if a class belongs to a stereotype. But if a class belongs to a stereotype all necessary (and sufficient) conditions must be satisfied.

e.g. 
    <stereotype id="util">
        <postfix name="Util" condition="sufficient" />
        <package name=".*" condition="necessary" />
        <interface name="info.novatec.architecture.check.testclasses.core.fwk.common.util.Util" condition="necessary" />
    </stereotype>
This class is a util stereotype, as the class name ends with 'Util'. It also complies with the "any package" rule and the required interface to implement.

    package info.novatec.architecture.check.testclasses.app1;
    public class DateUtil implements info.novatec.architecture.check.testclasses.core.fwk.common.util.Util{}

This class is not a util stereotype, as the class does not end with 'Util' as a sufficient condition.

    package info.novatec.architecture.check.testclasses.app1;
    public class DateUtility implements info.novatec.architecture.check.testclasses.core.fwk.common.util.Util{}


#### postfix 
    <postfix name="Util" condition="sufficient" />
If a postfix is defined, a class of this stereotype must end with this postfix. E.g. DateUtil but not DateUtility

#### package
    <package name="^([a-z]+[a-z0-9\.]*)\.data\.dto(\.[a-z][a-z0-9]*)*$" condition="necessary"/>
The checked class must be in a package that starts with one of the applicationpackages and matches the regular expression. In the example above somewhere in the package name must be a "data.dto" and all other signs before and after "data.dto" are restricted to specific chars. 
info.novatec.architecture.check.testclasses.app1.data.dto.test is a valid package name for a dto.

#### annotation
    <annotation condition="necessary">
        <annotationname name="info.novatec.architecture.check.testclasses.core.fwk.common.bl.bf.BusinessFunctionStereotype"/>
        <annotationname name="javax.ejb.LocalBean"/>
    </annotation>
The class must be annotated with one of the given annotations either BusinessFunctionStereotype or LocalBean.

Maybe a combination of multiple Annotation define a stereotype.
    <annotation name="javax.ejb.Singleton" condition="necessary"/>
    <annotation name="javax.ejb.LocalBean" condition="necessary"/>
The class must be annotated with all of the defined annotations. Annotations of superclasses/interfaces are ignored.


#### baseclass
    <baseclass name="info.novatec.architecture.check.testclasses.core.fwk.api.data.dto.Pojo" condition="necessary"/>
The class must extend directly from the defined class. Because checkstyle is a source parser indirect extension does not work. It only works if a postfix with the sufficient condition is also defined for a stereotype and the direct superclass has the same postfix. When checking the superclass, this superclass must extends the baseclass.
* APojo extends BPojo extends Pojo -> all checks are ok
* APojo extends B extends Pojo -> fails for APojo

To solve this the following syntax can be used

    <baseclass condition="necessary">
        <baseclassname name="...Pojo"/>
        <baseclassname name="...B"/>
    </baseclass>
So the class must either extend from Pojo or from B.

#### interface
    <interface name="info.novatec.architecture.check.testclasses.core.fwk.common.util.Util" condition="necessary" />
The class must implement the interfaces Util1. Because checkstyle is a source parser the interface must be part of the implements statement of the checked classes. Indirect implementation of a interface by its superclass or another interface leads to an error.

    <interface condition="necessary">
        <interfacename name="...Util"/>
        <interfacename name="...C"/>
    </interface >
So the class must either implement Util or C.

#### allowoverride
The following tags can have the optional allowoverride tag, which is by default false. Setting this to true allows a module to override this definition of the stereotype. The mechanism is described in the section [checkstyle-stereotype-override.xml](#checkstyle-stereotype-override.xml)
* annotation
* annotationname
* baseclass
* baseclassname
* interface
* interfacename

# checkstyle-stereotype-override.xml
Sometimes it is necessary to change the stereotypes and dependencies for a specific module of the software. 
E.g.
* An stereotype must implement a different interface than the one(s) defined by the central configuration file check-style-stereotype.xml.
* A stereotype has no postfix but the classes of this stereotype have a deep inheritance hierarchy. In this case each class that acts as a superclass for another one has to be put in check-style-stereotype.xml.

To avoid changing the central configuration file every time or defining module specific confitions, some of the conditions in the central configuration file can be marked with allowedoverride="true". A module specfic file is required afterwards: checkstyle-stereotype-override.xml (same name as the central file with "-override"-suffix). This file can be validated against another [XSD-Schema](../blob/master/stereotype.check.plugin/src/main/resources/checkstyle-stereotype-override.xsd). A complete example can be found in the repository: 
* [central configuration](../blob/master/stereotype.check.plugin.test/src/test/resources/stereotype-allowoverride.xml)
* [module configration](../blob/master/stereotype.check.plugin.test/src/test/resources/stereotype-allowoverride-override.xml) 

#### dependency
A dependency that is allowed in the central file can be disallowed in the module file. A dependency that is not allowed in the central file can not be allowed in the module file. If this would be allowed the module can override the architecture implicitly defined be the central file. But with the possibility to disallow a dependency the module can be more strict from an architectural view.

    <dependency from="view" to="view" allowed="false"/>

In this case a dependency from a view to another view is not allowed in the module, while it was allowed in the central file.

#### stereotype
For each condition of a stereotype that can be overriden in the module file, the condition in the central file must have the allowedoverride="true" attribute. Then the module file can have a stereotype definition containing the overridable conditions.

**central file**

    <stereotype id="view">
        <postfix name="View" condition="sufficient"/>
        <annotation condition="sufficient" allowoverride="true">
            <annotationname name="info.novatec.architecture.check.testclasses.core.fwk.common.ul.ViewStereotype"/> 
        </annotation>
        <interface name="info.novatec.architecture.check.testclasses.core.fwk.common.ul.View" condition="sufficient"/>
        <package name="^([a-z]+[a-z0-9\.]*)\.main(\.[a-z][a-z0-9]*)*\.ul\.wt(\.[a-z][a-z0-9]*)*$" condition="necessary"/>
    </stereotype>

**module file**

    <stereotype id="view">
        <annotation condition="sufficient">
            <annotationname name="info.novatec.architecture.check.testclasses.app1.main.ul.App1TypedViewStereotype" />
        </annotation>
    </stereotype>

In this case the annotation of the stereotype view is replaced by the module file.

**OverrideMode**
The default OverrideMode is that the module configuration replaces the central configuration. For interfaces and baseclasses the module configuration can define that the central configuration is extended.

***central file***
    <stereotype id="businessservice">
        <postfix name="Bs" condition="sufficient" />
        <annotation name="javax.ejb.Remote" condition="necessary" />
        <interface name="info.novatec.architecture.check.testclasses.core.fwk.api.bl.bs.BusinessService" condition="sufficient" allowoverride="true" />
        <package name="^([a-z]+[a-z0-9\.]*)\.shared(\.[a-z][a-z0-9]*)*\.bl\.bs(\.[a-z][a-z0-9]*)*$" condition="sufficient" />
    </stereotype>

***module file***

    <stereotype id="businessservice">
        <interface condition="sufficient" overridemode="extend">
            <interfacename name="info.novatec.architecture.check.testclasses.core.fwk.api.bl.bs.ApiBusinessService" />
        </interface>
    </stereotype>

With this configuration a business service can implement either BusinessService or ApiBusinessService.