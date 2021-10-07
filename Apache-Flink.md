# Learning Resources

* [Official documentation](https://beam.apache.org/documentation/runners/flink/)

* [5 Steps to Get Started with Data Processing in Python Using Apache Beam](https://maximilianmichels.com/2020/getting-started-with-beam-python/)

* 🎥 [Beam on Flink: How does it actually work? - Maximilian Michels](https://www.youtube.com/watch?v=hxHGLrshnCY)

* 🎥 [Python Streaming Pipelines with Beam on Flink](https://www.youtube.com/watch?v=kOQZ00CCrSs)

# Development

Test code::

    import apache_beam as beam
    import apache_beam.transforms.window as window
    from apache_beam.options.pipeline_options import PipelineOptions

    def run_pipeline():
        # Load pipeline options from the script's arguments
        options = PipelineOptions()
        # Create a pipeline and run it after leaving the 'with' block
        with beam.Pipeline(options=options) as p:
            # Wrap in paranthesis to avoid Python indention issues
            (
                p
                # Load some dummy data, this can be replaced with a proper source later on
                | "Create words" >> beam.Create(["to be or not to be"])
                # Split the words into one element per word
                | "Split words" >> beam.FlatMap(lambda words: words.split(" "))
                # We are assigning a count of 1 to every word (very relevant if we had more data)
                | "Pair with 1" >> beam.Map(lambda word: (word, 1))
                # We are interested in 10 second periods of words
                | "Window of 10 seconds" >> beam.WindowInto(window.FixedWindows(10))
                # Group all the values (counts) of each unique word
                | "Group by key" >> beam.GroupByKey()
                # Sum the counts for each word and return the result
                | "Sum word counts" >> beam.Map(lambda kv: (kv[0], sum(kv[1])))
                # Just print to the console for testing
                | "Print to console" >> beam.Map(lambda wordcount: print(wordcount))
            )

    if __name__ == "__main__":
        run_pipeline()


* [Quickstart](https://ci.apache.org/projects/flink/flink-docs-release-1.13/docs/try-flink/local_installation/)

        brew install apache-flink
        /usr/local/Cellar/apache-flink/1.13.2/libexec/bin/start-cluster.sh

        docker run -p=50000:50000 apache/beam_python3.8_sdk:2.31.0 --worker_pool

        docker run -p=8098:8098 -p=8097:8097 -p=8099:8099 apache/beam_flink1.13_job_server

        python wordcount.py --runner=FlinkRunner --flink_master=192.168.0.52:8081  --environment_type=EXTERNAL --environment_config=localhost:50000 --job_endpoint=localhost:8099 --artifact_endpoint=localhost:8098


The test code works when we run the beam with LOOPBACK option (see: https://beam.apache.org/documentation/runtime/sdk-harness-config/ )

        python wordcount.py --runner=FlinkRunner --flink_master=192.168.0.52:8081  --environment_type=LOOPBACK --job_endpoint=localhost:8099 --artifact_endpoint=localhost:8098

# Useful links:

* https://stackoverflow.com/questions/57851158/how-do-i-run-beam-python-pipelines-using-flink-deployed-on-kubernetes/62881644#62881644

# Beam on Flink

[[https://i.imgur.com/fffm71A.png]]
