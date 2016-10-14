# Checkstyle configuration
Add the module StereotypeCheck as shown below to your checkstyle configuration file.

We suggest to set the severity of the check from warning to error,after your have refactored your code to have no problems from this check. This helps to get fast feedback, because most build tools/IDEs break on errors by default.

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
The checkstyle-stereotype.xml is the central configuration file. If you have many modules that should to follow this configuration, version this file in e central repository and distribute it to the mdoules by your build tool.
The content of this file can be validated against an [XSD-Schema](../blob/master/stereotype.check.plugin/src/main/resources/checkstyle-stereotype.xsd).

# checkstyle-stereotype-override.xml