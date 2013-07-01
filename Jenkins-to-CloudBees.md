```ruby
File.open('/tmp/jobs.txt', 'w') do |txt|
  Dir.glob('/path/to/.jenkins/jobs/*/*') do |f|
    puts "File: #{f}"
    txt.puts f if ['config.xml', 'nextBuildNumber'].include? File.basename(f)
  end
end
```

```bash
tar czPf jobs.tar -T /tmp/jobs.txt 
```

```bash
scp username@the.example.com:/tmp/jobs.tar .
```