import unittest
from EmotionDetection.emotion_detection import emotion_detector


class TestEmotionDetection(unittest.TestCase):

    def test_anger(self):
        response = emotion_detector("I hate working long hours")
        self.assertEqual(response['dominant_emotion'], 'anger')

    def test_joy(self):
        response = emotion_detector("I am glad this happened")
        self.assertEqual(response['dominant_emotion'], 'joy')

    def test_sadness(self):
        response = emotion_detector("I am feeling sad today")
        self.assertEqual(response['dominant_emotion'], 'sadness')

    def test_fear(self):
        response = emotion_detector("I am afraid of the dark")
        self.assertEqual(response['dominant_emotion'], 'fear')

    def test_disgust(self):
        response = emotion_detector("That is disgusting")
        self.assertEqual(response['dominant_emotion'], 'disgust')


if __name__ == '__main__':
    unittest.main()
