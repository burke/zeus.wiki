## Spinach
(copied from [#114](https://github.com/burke/zeus/issues/114))

    require 'zeus/rails'

    class Popeye < Zeus::Rails
      def spinach_environment
        require 'spinach'
      end

      def spinach
        spinach_main = Spinach::Cli.new(ARGV.dup)
        spinach_main.init_reporter
        exit spinach_main.run
      end
    end

    Zeus.plan = Popeye.new