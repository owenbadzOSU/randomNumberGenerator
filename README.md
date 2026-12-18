# Random Number Generator Microservice

A small ZeroMQ microservice that returns a random integer within a requested range. Any program that can send JSON over a ZeroMQ REQ socket can use it.

## Requirements

- Python 3
- [pyzmq](https://pypi.org/project/pyzmq/)

```bash
pip install pyzmq
```

## Running the Service

```bash
python service.py
```

The service binds to `tcp://*:5556` and prints a message when it is ready. It handles one request at a time and runs until stopped (Ctrl+C).

## Communication Contract

The service uses a ZeroMQ **REQ/REP** pattern. The client connects with a `REQ` socket, sends one JSON request, and waits for one JSON reply. Each request must be followed by reading its reply before the next request is sent.

### Request

Send a JSON object with two integer fields:

| Field | Type    | Description                         |
| ----- | ------- | ----------------------------------- |
| `min` | integer | Lower bound of the range (inclusive) |
| `max` | integer | Upper bound of the range (inclusive) |

```json
{ "min": 1, "max": 10 }
```

### Response

**Success**

```json
{ "status": true, "number": 7 }
```

| Field    | Type    | Description                                   |
| -------- | ------- | --------------------------------------------- |
| `status` | boolean | `true`                                        |
| `number` | integer | Random integer where `min <= number <= max`  |

**Failure** (`min` or `max` is not an integer)

```json
{ "status": false, "message": "Either the range values are not ints or they were not included" }
```

## Example Client

```python
import zmq

context = zmq.Context()
socket = context.socket(zmq.REQ)
socket.connect("tcp://localhost:5556")

socket.send_json({"min": 1, "max": 10})
response = socket.recv_json()

if response["status"]:
    print("Random number:", response["number"])
else:
    print("Error:", response["message"])
```

## Testing

With the service running in one terminal, run the included test client in another:

```bash
python test.py
```

It sends two valid requests (`1–10` and `50–100`) and one invalid request (`min` set to a string), and prints each response.

## Project Structure

```
randomNumberGenerator/
├── service.py   # The microservice
└── test.py      # Example client / test requests
```

## Notes

- The service uses port `5556`. To change it, edit the `bind` address in `service.py` and the `connect` address in your client.
- Requests must contain both `min` and `max`, with `min <= max`. Other input is not handled gracefully (see below).


## Author

Owen Badzinski
