    math.ceil(querier.query['num_results'] / 10)
will get you the number of pages after

    querier.send_query(query)
is run.