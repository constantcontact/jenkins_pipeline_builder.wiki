The jenkins pipeline builder supports many jenkins plugins natively, and also supports the ability to define any that are not already in the system. All plugins are defined by writing an extension using the extension DSL. Multiple versions of the same extension are supported (for when the xml differs between versions).

### Custom Extensions

To add a custom extension simply create an 'extensions' folder in your pipeline directory. Create a .rb file for each extension you want to add. Each extension is contained inside a type block. Valid types are builder, job_attribute, publisher, trigger and wrapper. Builders, publishers, triggers and wrappers are all contained in a similarly named node in the xml. Job attributes anything that is on the root of the xml.

Here's an example of a very simple wrapper.

```ruby
wrapper do
  name :ansicolor
  plugin_id 'ansicolor'
  announced false
  jenkins_name 'Color ANSI Console Output'
  description 'This plugin adds support for ANSI escape sequences, including color, to Console Output.'
  parameters false
  xml do |_|
    send('hudson.plugins.ansicolor.AnsiColorBuildWrapper') do
      colorMapName 'xterm'
    end
  end
end
```

Here's the same wrapper supporting multiple versions of the plugin with different xml (this is a fake example).

```ruby
wrapper do
  name :ansicolor
  plugin_id 'ansicolor'
  announced false
  jenkins_name 'Color ANSI Console Output'
  description 'This plugin adds support for ANSI escape sequences, including color, to Console Output.'
  version '0' do
    parameters false
    xml do |_|
      send('hudson.plugins.ansicolor.AnsiColorBuildWrapper') do
        colorMapName 'xterm'
      end
    end
  end
  version '2.0' do
    parameters false
    xml do |_|
      newKey do
        colorMapName 'xterm'
      end
    end
  end
end
```

All of the plugins that are supported by default are added using the same methods here. You can view them [here](https://github.com/constantcontact/jenkins_pipeline_builder/tree/master/lib/jenkins_pipeline_builder/extensions).

The name, plugin_id and xml keywords are required. The rest are optional. The keywords available are below:

* name: the name of the key in yaml or json
* plugin_id: the plugin name/id in jenkins
* announced: boolean, does the generator display that this plugin is installed? Useful reminder for custom plugins. Optional, defaults to true.
* jenkins_name: The name that appears in the jenkins UI. Optional.
* description: A description of the plugin (often stolen from the jenkins wiki). Optional.
* parameters: Either false or a list of accepted parameters. If there is a list of parameters then the generator will return an error if anything is passed to it that isn't on that list. False will return an error if any parameters are passed. Optional, defaults to accept all parameters.
* xml: takes a block and runs it to generate the xml for the extension. The block is executed on a [Nokogiri XML Builder](http://www.rubydoc.info/github/sparklemotion/nokogiri/Nokogiri/XML/Builder) object. Ruby code can be executed inside as well. You will need to use send to create any xml paths that have a period inside.
* before: This block is executed before we build the xml. Use it to clean up any xml that may already be in the system. (Ideally this isn't needed). This is executed on the nokogiri root object, so you can do xpath and css selectors inside. Optional.
* after: This block is executed after we build the xml. Use it to clean up any xml that is wrongly generated (and then file a bug about the bad xml). This is executed on the nokogiri root object, so you can do xpath and css selectors inside. Optional.
* version: Allows for the grouping of xml, before and after blocks for multiple versions. Optional, if not provided the blocks default to a minimum version of 0.